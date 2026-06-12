# Research: sources/gcc/gcc/m2/mc-boot/GRTint.cc

## Purpose
`GRTint.cc` implements the runtime interrupt/event dispatcher used with the coroutine layer. It abstracts file-descriptor readiness and relative timers into numbered vectors prioritized by coroutine interrupt level.

## Important APIs/Data Structures
The key structure is `RTint_Vector`, which stores vector type (`input`, `output`, or `time`), priority, attached argument, list links, vector number, file descriptor, relative/absolute timeout handles, and a `queued` flag. Global state includes `VecNo`, the `Exists` vector list, per-priority `Pending` queues, a semaphore `lock`, and `initialized`. Exported APIs create vectors, attach payloads, queue/dequeue vectors, query timer state, and listen for the next eligible interrupt.

## Control Flow
`init` creates the semaphore and empties the global lists. `InitInputVector` and `InitOutputVector` deduplicate by `(fd,type)` while `InitTimeVector` always creates a fresh timer vector. `IncludeVector` adds a vector to the pending queue and computes absolute expiration for timers. `Listen` scans pending vectors above a priority threshold, builds `fd_set`-like objects through `Selective`, chooses the earliest timer deadline, optionally detects deadlock when blocking with no runnable threads and no active interrupts, then calls `RTco_select`. After `select`, `activatePending` dispatches ready vectors through the supplied callback and clears one-shot readiness state from the temporary fd/time objects.

## Dependencies
This file depends on `GM2RTS`, `GStorage`, `GRTco`, `GCOROUTINES`, `Glibc`, `GAssertion`, and `GSelective`.

## Integration Points
The coroutine scheduler can use `Listen` as an idle wait path. Timeouts are represented with `Selective_Timeval`, and readiness callbacks use the `RTint_DispatchVector` ABI from `GRTint.h`. This file is also one of the main consumers of the `RTco_select` thread-safe wrapper.

## Risks
The dispatcher is entirely global and manually synchronized. Vectors are allocated but never freed in this file. Timer and fd-set objects are reallocated on each `Listen`. Deadlock detection is intentionally fatal. Scheduling cost is linear in the size of all pending queues, and timer ordering is recomputed by scan rather than a heap.

## Test/Build Signals
`_M2_RTint_init` forces initialization. The file contains many `Assertion_Assert` checks around time arithmetic and `select` setup, which are strong runtime signals during debug-style builds. Good tests include duplicate vector creation, timer rearming, deadlock paths, and dispatch ordering by priority.
