# Research: sources/gcc/libgcc/config/mips/gthr-mipssde.h

## Purpose
This header adapts the MIPS SDE thread library to GCC's generic `__gthread_*` interface. It lets libgcc and libobjc use thread keys, once control, and mutexes without knowing the native `sdethread` API.

## Important APIs/Data Structures
It defines typedef mappings for `__gthread_key_t`, `__gthread_once_t`, `__gthread_mutex_t`, and a custom `__gthread_recursive_mutex_t` wrapper that stores recursion depth, owner, and the underlying SDE mutex. Inline entry points include __gthrw, __gthread_active_p, __gthread_once, __gthread_key_create, __gthread_key_delete, __gthread_getspecific, and 10 more and the weak-reference machinery is driven by macros such as GCC_GTHR_MIPSSDE_H, __GTHREADS, __GTHREAD_MUTEX_INIT, __GTHREAD_ONCE_INIT, __GTHREAD_RECURSIVE_MUTEX_INIT_FUNCTION, __gthrw, and 1 more.

## Control Flow
Most functions are small inline adapters. `__gthread_active_p` decides whether weakly linked thread support is present, then the wrappers either forward to `__sdethread_*` calls or return no-thread fallbacks. Recursive mutex operations add owner tracking and depth counting around the plain mutex API.

## Dependencies
It depends on <sdethread.h>, <unistd.h> and on build-time support for the `SUPPORTS_WEAK` and `GTHREAD_USE_WEAK` configuration macros.

## Integration Points
GCC runtime libraries include this header when they need the gthread abstraction on MIPS SDE targets. The exact function names and typedefs must match the generic gthr contract used throughout the compiler runtime.

## Risks
Weak-link probing means behavior changes depending on what the final link provides. The recursive mutex emulation is also intentionally lightweight, so misuse around ownership or destroy semantics would not be caught aggressively.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
