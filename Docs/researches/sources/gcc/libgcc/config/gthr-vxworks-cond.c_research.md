# Research: sources/gcc/libgcc/config/gthr-vxworks-cond.c

## Purpose
Implements the condition-variable subset of the VxWorks gthread backend using semaphore-based emulation.

## Important APIs/Data Structures
- Condition objects are binary semaphores created with `semBCreate`.
- Wait uses `semExchange` to release the mutex and sleep atomically.
- Broadcast uses `semFlush` to release all waiters.

## Control Flow
Initialization creates an empty binary semaphore, wait exchanges the mutex for the condition and reacquires the mutex afterward, and destroy/broadcast forward directly to the matching semaphore operations.

## Dependencies
Depends on VxWorks semaphore APIs and the gthread typedefs/macros from `gthr-vxworks.h`.

## Integration Points
This module provides the out-of-line condition routines declared by the VxWorks gthread header.

## Risks
Condition semantics depend on the correctness of the semaphore-based emulation, especially around wakeup and mutex reacquisition ordering.

## Test/Build Signals
Build signal is availability of `semExchange` on supported VxWorks versions. Runtime signal is condition wait/broadcast validation with real mutex handoff.
