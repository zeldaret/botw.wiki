# A step-by-step BotW decomp example

This is a short example of decompiling a Breath of the Wild function to show what C++ decompilation with a modern compiler and a modern codebase looks like.

## Pseudocode

```cpp
bool __cdecl BaseProc::acquire(BaseProc* this, ksys::act::ActorLinkConstDataAccess* accessor) {
    // [COLLAPSED LOCAL DECLARATIONS. PRESS KEYPAD CTRL-"+" TO EXPAND]

    if (this->_.state == ActorState_Delete)
        return 0;
    if (ksys::act::BaseProcMgr::isHighPriorityThread(BaseProcMgr::sInstance)) {
    LABEL_11:
        result = 1;
        accessor->actor = this;
    } else {
        v5 = this->_.refCount & ~((int)this->_.refCount >> 0x1F);
        pRefCount = &this->_.refCount;
        while (1) {
            while (1) {
                v7 = __ldxr(pRefCount);
                if (v7 != v5)
                    break;
                if (!__stxr(v5 + 1, pRefCount)) {
                    accessor->acquired = 1;
                    goto LABEL_11;
                }
            }
            if (v7 == 0xFFFFFFFF)
                break;
            a1 = 0LL;
            sead::TickSpan::setNanoSeconds((__int64)&a1, 1LL);
            v9.mSpan = a1;
            sead::Thread::sleep(v9);
            v5 = v7;
        }
        result = 0;
    }
    return result;
}
```

Hex-Rays did a relatively decent job at producing readable pseudocode, but this will not give us a matching function as is. The function must first be cleaned up and then rewritten and reimplemented in C++.

Functions should NOT be copied verbatim from the original executable, anyway.

## De-inlining pass

When decompiling modern code, one of the first things that should be done is identify inline functions and replace them with function calls in the pseudocode if you are having trouble following the logic. This will usually dramatically simplify the function and let you get rid of gotos.

* BaseProcMgr is a singleton and like all other singletons, it has a private member called sInstance which points to the singleton instance. It is accessed using `instance()`.
* The nested while loop is an inlined version of a standard compare-and-swap (CAS) loop. ActorBase/BaseProc's refCount member is a `sead::Atomic<int>` (an atomic integer), so it makes sense to see atomic operations! The CAS operation is implemented in `AtomicBase<T>::compareExchange`.
* `a1 = 0LL;` is an inlined constructor for sead::TickSpan. We can replace it with `sead::TickSpan a1;`. How can we know a1 is a TickSpan? Well, the next line gives it away; a1 is passed as the instance argument to a sead::TickSpan member function.

```cpp
bool __cdecl BaseProc::acquire(BaseProc* this, ksys::act::ActorLinkConstDataAccess* accessor) {
    // [COLLAPSED LOCAL DECLARATIONS. PRESS KEYPAD CTRL-"+" TO EXPAND]

    if (this->_.state == ActorState_Delete)
        return 0;
    if (ksys::act::BaseProcMgr::instance()->isHighPriorityThread()) {
    LABEL_11:
        result = 1;
        accessor->actor = this;
    } else {
        v5 = this->_.refCount & ~((int)this->_.refCount >> 0x1F);
        while (1) {
            int v7;
            if (mRefCount.compareExchange(v5, v5 + 1, &v7)) {
                accessor->acquired = 1;
                goto LABEL_11;
            }
            if (v7 == 0xFFFFFFFF)
                break;
            sead::TickSpan a1;
            sead::TickSpan::setNanoSeconds((__int64)&a1, 1LL);
            v9.mSpan = a1;
            sead::Thread::sleep(v9);
            v5 = v7;
        }
        result = 0;
    }
    return result;
}
```

## C++-ification pass

This decompilation pass consists in getting rid of C-style syntax and constructs that are only part of the pseudocode because Hex-Rays (and Ghidra) can only emit C pseudocode.

In this case, the decomp repo already had the class definition for BaseProc, ActorLinkConstDataAccess, the State enum, etc. so all we have to do is Find & Replace. `this->` is usually unnecessary and the convention in BotW is to omit it whenever possible, considering that member variables are already prefixed with `m`.

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (BaseProcMgr::instance()->isHighPriorityThread()) {
    LABEL_11:
        result = 1;
        accessor.actor = this;
    } else {
        v5 = mRefCount & ~((int)mRefCount >> 0x1F);
        while (1) {
            int v7;
            if (mRefCount.compareExchange(v5, v5 + 1, &v7)) {
                accessor.acquired = 1;
                goto LABEL_11;
            }
            if (v7 == -1)
                break;
            sead::TickSpan a1;
            a1.setNanoSeconds(1);
            sead::Thread::sleep(a1);
            v5 = v7;
        }
        result = 0;
    }
    return result;
}
```

## Cleanup pass

`mRefCount & ~((int)mRefCount >> 0x1F)` is the equivalent of `max(0, mRefCount)`. If you have heard of [two's complement](https://en.wikipedia.org/wiki/Two%27s_complement), you probably already know this, but how the optimization works is that `(int)mRefCount >> 0x1F` does an arithmetic (signed) shift starting from the sign bit (the 31st bit):

* If the integer is negative, the sign bit will be set and `(int)mRefCount >> 0x1F` evaluates to 0xFFFFFFFF. The whole expression evaluates to `x & ~0xFFFFFFFF` = `x & 0` = 0.
* If the integer is positive or zero, the sign bit is zero, so `mRefCount` is masked with 0xFFFFFFFF, which leaves the value unchanged.

Let's replace that ugly expression:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (BaseProcMgr::instance()->isHighPriorityThread()) {
    LABEL_11:
        result = 1;
        accessor.actor = this;
    } else {
        v5 = std::max(0, mRefCount);
        while (1) {
            int v7;
            if (mRefCount.compareExchange(v5, v5 + 1, &v7)) {
                accessor.acquired = 1;
                goto LABEL_11;
            }
            if (v7 == -1)
                break;
            sead::TickSpan a1;
            a1.setNanoSeconds(1);
            sead::Thread::sleep(a1);
            v5 = v7;
        }
        result = 0;
    }
    return result;
}
```

And rename local variables:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (BaseProcMgr::instance()->isHighPriorityThread()) {
    LABEL_11:
        result = 1;
        accessor.actor = this;
    } else {
        int ref_count = std::max(0, mRefCount);
        while (1) {
            int current_ref_count;
            if (mRefCount.compareExchange(ref_count, ref_count + 1, &current_ref_count)) {
                accessor.acquired = 1;
                goto LABEL_11;
            }
            if (current_ref_count == -1)
                break;
            sead::TickSpan span;
            span.setNanoSeconds(1);
            sead::Thread::sleep(span);
            ref_count = current_ref_count;
        }
        result = 0;
    }
    return result;
}
```

## Control flow cleanup

Explicit return value variables like `result` are usually unnecessary:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (BaseProcMgr::instance()->isHighPriorityThread()) {
    LABEL_11:
        accessor.actor = this;
        return true;
    } else {
        int ref_count = std::max(0, mRefCount);
        while (1) {
            int current_ref_count;
            if (mRefCount.compareExchange(ref_count, ref_count + 1, &current_ref_count)) {
                accessor.acquired = 1;
                goto LABEL_11;
            }
            if (current_ref_count == -1)
                break;
            sead::TickSpan span;
            span.setNanoSeconds(1);
            sead::Thread::sleep(span);
            ref_count = current_ref_count;
        }
        return false;
    }
}
```

The while loop can also be rewritten to have a clearer exit condition:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (BaseProcMgr::instance()->isHighPriorityThread()) {
    LABEL_11:
        accessor.actor = this;
        return true;
    } else {
        int ref_count = std::max(0, mRefCount);
        int current_ref_count;
        while (!mRefCount.compareExchange(ref_count, ref_count + 1, &current_ref_count)) {
            if (current_ref_count == -1)
                return false;
            sead::TickSpan span;
            span.setNanoSeconds(1);
            sead::Thread::sleep(span);
            ref_count = current_ref_count;
        }
        accessor.acquired = 1;
        goto LABEL_11;
    }
}
```

Don't worry about reordering variable declarations here. Clang is a very reasonable compiler.

Now, the goto can easily be removed:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (BaseProcMgr::instance()->isHighPriorityThread()) {
    } else {
        int ref_count = std::max(0, mRefCount);
        int current_ref_count;
        while (!mRefCount.compareExchange(ref_count, ref_count + 1, &current_ref_count)) {
            if (current_ref_count == -1)
                return false;
            sead::TickSpan span;
            span.setNanoSeconds(1);
            sead::Thread::sleep(span);
            ref_count = current_ref_count;
        }
        accessor.acquired = 1;
    }
    accessor.actor = this;
    return true;
}
```

This can obviously be further simplified:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;
    if (!BaseProcMgr::instance()->isHighPriorityThread()) {
        int ref_count = std::max(0, mRefCount);
        int current_ref_count;
        while (!mRefCount.compareExchange(ref_count, ref_count + 1, &current_ref_count)) {
            if (current_ref_count == -1)
                return false;
            sead::TickSpan span;
            span.setNanoSeconds(1);
            sead::Thread::sleep(span);
            ref_count = current_ref_count;
        }
        accessor.acquired = 1;
    }
    accessor.actor = this;
    return true;
}
```

## Final version

After yet another minor cleanup (using true instead of 1 for booleans) and changing member names to match the codebase, this matched on the first try:

```cpp
bool BaseProc::acquire(ActorLinkConstDataAccess& accessor) {
    if (mState == State::Delete)
        return false;

    if (!BaseProcMgr::instance()->isHighPriorityThread()) {
        int ref_count = std::max(0, mRefCount.load());
        int current_ref_count;
        while (!mRefCount.compareExchange(ref_count, ref_count + 1, &current_ref_count)) {
            if (current_ref_count == -1)
                return false;

            sead::TickSpan span;
            span.setNanoSeconds(1);
            sead::Thread::sleep(span);
            ref_count = current_ref_count;
        }
        accessor.mAcquired = true;
    }

    accessor.mProc = this;
    return true;
}
```

Rigidly following these steps is usually unnecessary but it can help a lot with larger functions, especially those that call many sead::SafeString inline functions. As with any kind of proper reverse engineering, understanding the code and not sticking too close to the pseudocode is *key*.
