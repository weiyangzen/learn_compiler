# Research: sources/gcc/libgcc/gthr-posix.h

## Purpose
Provides the POSIX-backed implementation of GCC's `gthr` threading abstraction for `libgcc`, `libstdc++`, `libobjc`, and `libgcov`. The file translates GCC's internal thread API into `pthread` calls and contains special handling for platforms where weak pthread references may exist without an actually active threading runtime.

## Important APIs/data structures
- `__gthread_*` wrappers such as `__gthread_mutex_lock`, `__gthread_once`, `__gthread_create`, and condition/rwlock helpers.
- Typedef bridge layer: `__gthread_t`, `__gthread_mutex_t`, `__gthread_cond_t`, `__gthread_time_t`.
- Weak reference machinery via `__gthrw`, `__gthrw2`, and `GTHREAD_USE_WEAK`.
- Objective-C support helpers such as `__gthread_objc_thread_detach`, `__gthread_objc_mutex_allocate`, and TLS state `_objc_thread_storage`.

## Control flow
The header first establishes feature macros and type aliases, then declares weak or direct bindings to pthread entry points. Runtime behavior hinges on `__gthread_active_p()`: on some targets it probes libc/libpthread state using sentinel symbols or one-time initialization, while on others it returns a constant true/false. Most inline wrappers either forward directly to pthread or short-circuit when threading is inactive. `_LIBOBJC` builds take a separate path with thread creation, scheduling, TLS, mutex, and condition helpers tailored to libobjc.

## Dependencies
- System headers: `pthread.h`, sometimes `unistd.h`, `sched.h`, and libobjc `config.h`.
- GCC configuration macros from `gthr.h`/`gthr-default.h`, `SUPPORTS_WEAK`, `__GLIBC__`, `_POSIX_*`.
- Libobjc allocation and thread ABI types when `_LIBOBJC` is enabled.

## Integration points
- Included indirectly through `gthr.h` as the selected backend.
- Consumed by `libgcov-interface.c` for `__gcov` locking.
- Used by C++ runtime pieces that need thread-safe static initialization and mutex primitives.
- Supplies libobjc's thread backend on POSIX targets.

## Risks
- Correctness depends on subtle platform probes for "threads are actually active", especially on Solaris, FreeBSD, HP-UX, glibc, and Bionic.
- Weak reference behavior and stub pthread implementations can cause false positives or false negatives if platform assumptions drift.
- Recursive mutex initialization depends on platform-specific pthread initializer support.

## Test/build signals
- Controlled by compile-time macros like `__GTHREADS`, `__GTHREADS_CXX0X`, `_GTHREAD_USE_MUTEX_TIMEDLOCK`, and `_LIBOBJC`.
- Build success requires the chosen target configuration to supply matching pthread declarations and feature macros.
- Runtime signals are indirect: thread-safe `__gcov` dumping, working libobjc threading, and correct condition-variable support for libsupc++ deadlock fixes.
