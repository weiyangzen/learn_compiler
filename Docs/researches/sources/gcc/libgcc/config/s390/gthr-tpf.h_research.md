# Research: sources/gcc/libgcc/config/s390/gthr-tpf.h

## Purpose
Defines the libgcc/libobjc thread abstraction layer for S/390 TPF. It wraps pthread primitives with lightweight checks that avoid issuing thread-library calls when execution is not currently running in a thread context.

## Important APIs/Data Structures
- Functions: __gthrw, __gthread_once, __gthread_key_create, __gthread_key_delete, __gthread_getspecific, __gthread_setspecific, __gthread_mutex_destroy, __gthread_mutex_lock, __gthread_mutex_trylock, __gthread_mutex_unlock, __gthread_recursive_mutex_lock, __gthread_recursive_mutex_trylock, __gthread_recursive_mutex_unlock, __gthread_recursive_mutex_init_function, __tpf_pthread_active, __gthread_recursive_mutex_destroy.
- Key macros/constants: GCC_GTHR_TPF_H, __GTHREADS, _REENTRANT, __GTHREAD_RECURSIVE_MUTEX_INIT, __GTHREAD_MUTEX_INIT, __GTHREAD_ONCE_INIT, __GTHREAD_RECURSIVE_MUTEX_INIT_FUNCTION, NOTATHREAD, ECBBASEPTR, ECBPG2PTR, CE2THRCPTR, __tpf_pthread_active, __gthrw, __gthrw_.
- Types/data structures: pthread_key_t, pthread_once_t, pthread_mutex_t.
- Included headers: <pthread.h>, <unistd.h>.

## Control Flow
Entry logic is centered on `__gthrw`. Additional helpers in the same file include __gthread_once, __gthread_key_create, __gthread_key_delete, __gthread_getspecific, __gthread_setspecific, __gthread_mutex_destroy, __gthread_mutex_lock, __gthread_mutex_trylock, and 7 more.

## Dependencies
- Direct headers: <pthread.h>, <unistd.h>.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.
- Exposes libgcc/runtime entrypoints such as __gthrw, __gthread_once, __gthread_key_create, __gthread_key_delete, __gthread_getspecific, __gthread_setspecific, __gthread_mutex_destroy, __gthread_mutex_lock, and 8 more for compiler-emitted calls or runtime startup hooks.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
