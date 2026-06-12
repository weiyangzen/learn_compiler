# Research: sources/gcc/gcc/m2/mc-boot/GRTco.h

## Purpose
`GRTco.h` exposes the minimal thread, semaphore, coroutine-transfer, and thread-safe `select` primitives used by higher-level runtime code such as the interrupt dispatcher.

## Important APIs/Data Structures
The API includes `RTco_init`, `RTco_initThread`, `RTco_initSemaphore`, `RTco_wait`, `RTco_signal`, `RTco_transfer`, `RTco_waitThread`, `RTco_signalThread`, `RTco_currentThread`, `RTco_currentInterruptLevel`, `RTco_turnInterrupts`, and `RTco_select`. Handles are simple integers rather than opaque structs.

## Control Flow
This header has no implementation logic, but the exported API suggests a cooperative runtime with explicit transfer and semaphore coordination, plus a wrapper around `select` that is safe to call from that runtime.

## Dependencies
It includes `GSYSTEM.h` and `GRTentity.h`, indicating that the threading layer is expected to coexist with the runtime’s entity/group abstractions.

## Integration Points
`GRTint.cc` depends on this header for its global lock and for waiting on file descriptors or timers without breaking the coroutine model. Any scheduler or language runtime component needing interrupt-level tracking must also go through this surface.

## Risks
The integer-handle API is compact but weakly typed. The comments are repetitive and do not document ownership, failure modes, or scheduling semantics. Since the implementation is not in the listed subset, concurrency guarantees have to be inferred elsewhere.

## Test/Build Signals
This header is a declaration-only contract in the provided subset. Build validation comes from successful linkage with the corresponding runtime implementation and from downstream modules like `GRTint.cc` compiling cleanly against it.
