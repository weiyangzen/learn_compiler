# Research: sources/gcc/libgcc/config/gthr-vxworks-thread.c

## Purpose
Implements the C++11 thread, timed-mutex, timed-condition, join, detach, and self-management portions of the VxWorks gthread backend.

## Important APIs/Data Structures
- A per-thread control block records task id, return value, and synchronization semaphores.
- Timed waits convert absolute `timespec` deadlines into VxWorks ticks.
- Public APIs include create/join/detach/self, timed lock/wait, signal, equal, and yield.

## Control Flow
Thread creation allocates a control block, clones relevant task attributes, starts a VxWorks task running a wrapper, and later join/detach paths coordinate handoff and cleanup through semaphores. Timed primitives compute bounded tick waits before delegating to semaphore APIs.

## Dependencies
Depends on task APIs, semaphore APIs, clock APIs, TLS delete hooks, and the declarations in `gthr-vxworks.h`.

## Integration Points
This file is the execution engine behind `std::thread`-style support on capable VxWorks targets.

## Risks
Manual lifetime management for thread control blocks and the use of `CLOCK_REALTIME` for deadlines are the main correctness risks.

## Test/Build Signals
Build signal is successful compilation with `__GTHREADS_CXX0X`. Runtime signal is create/join/detach correctness and timeout behavior.
