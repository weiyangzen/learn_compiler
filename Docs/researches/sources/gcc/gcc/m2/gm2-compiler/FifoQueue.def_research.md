# Research: sources/gcc/gcc/m2/gm2-compiler/FifoQueue.def

## Purpose
This module defines a set of FIFO queues used to carry symbol identifiers between compiler passes while preserving discovery order.

## Important APIs/Data Structures
There is no exposed type; the interface is purely procedural. It provides paired enqueue/dequeue operations for five categories: sets, enumerations, subranges, constants, and constructors. Each operation moves a `CARDINAL`, which strongly suggests symbol-table indices or related IDs.

## Control Flow
The intended flow is pass-oriented: an earlier pass calls one of the `Put...IntoFifoQueue` procedures when it discovers work, and a later pass calls the matching `Get...FromFifoQueue` procedure to consume that work in original order. Separate procedure pairs imply separate internal queues per category rather than tagged items in one shared queue.

## Dependencies
This definition module has no imported dependencies, which keeps it usable from many parts of the frontend.

## Integration Points
It integrates with declaration and resolution passes that cannot complete all work immediately and must revisit certain symbol categories later. The category-specific API suggests tight coupling to pass structure elsewhere in the compiler.

## Risks
The interface does not expose emptiness checks or error returns, so consumers must know when a queue is expected to contain data. A caller that mismatches category or read order can silently corrupt pass behavior.

## Test/Build Signals
Useful signals are stable FIFO ordering across puts and gets and correct separation between the five internal queues. Build-level regressions would surface as missing procedure implementations rather than signature ambiguity, because the interface is flat and explicit.
