# Research: sources/gcc/gcc/m2/gm2-libs-ch/RTcodummy.c

## Purpose
Supplies no-op coroutine/thread primitives so builds can link even when the real coroutine runtime is absent.

## Important APIs/Data Structures
- Exported functions: RTco_wait, RTco_initSemaphore, RTco_signalThread, RTco_initThread, RTco_transfer, RTco_currentInterruptLevel, RTco_turnInterrupts, _M2_RTco_init
- Runtime hooks/registration points: _M2_RTco_init, _M2_RTco_finish

## Control Flow
Every exported entry point is a stub: wait/signal/transfer operations are no-ops, thread and semaphore constructors return `0`, and the init/finish hooks do nothing. The control flow is intentionally trivial so unresolved references disappear during non-threaded builds.

## Dependencies
The file has minimal direct dependencies and instead serves as a narrow ABI or declaration shim.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks.

## Risks
The stubs satisfy linkage but not behavior. If real threading/coroutine functionality is expected, the build may appear to work while silently running without concurrency semantics.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_RTco_init, _M2_RTco_finish. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
