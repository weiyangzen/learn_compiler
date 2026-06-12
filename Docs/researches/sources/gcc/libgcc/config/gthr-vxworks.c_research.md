# Research: sources/gcc/libgcc/config/gthr-vxworks.c

## Purpose
Implements VxWorks `__gthread_once` using a low-level test-and-set plus task-delay loop so one initializer runs while others wait.

## Important APIs/Data Structures
- `__gthread_once_t` carries `busy` and `done` state.
- `__release` clears the busy flag.
- `__gthread_once` acquires exclusive access, runs the initializer once, and releases the guard.

## Control Flow
The function first checks the done bit, spins until test-and-set succeeds, reruns the done check, invokes the initializer if still needed, marks completion, and finally releases the guard.

## Dependencies
Depends on the atomic primitive selected in `gthr-vxworks.h` and on VxWorks task delay support.

## Integration Points
This is the one-time initialization primitive used by the VxWorks TLS and thread subsystems.

## Risks
The implementation is reliable but contention-heavy, and exception-escape cleanup paths are delicate.

## Test/Build Signals
Build signal is correct symbol emission and compilation against the selected VxWorks atomic primitive. Runtime signal is exactly-once initialization under concurrent calls.
