# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LowIntegerPriorityQueue.ml

## Purpose
Implements a mutable priority queue optimized for low nonnegative integer priorities.

## Important APIs/data structures
`'a t` stores a resizable array of per-priority stacks, the lowest candidate bucket `best`, and a global `cardinal`. Core operations are `create`, `add`, `remove`, `is_empty`, `cardinal`, and `repeat`.

## Control flow
`add` resizes the outer bucket array if needed, pushes onto the chosen bucket, and lowers `best` when necessary. `remove_nonempty` scans upward from `best` until it finds a nonempty bucket, physically resets emptied buckets to a dummy stack, then pops one element. `repeat` drains the queue while allowing the callback to enqueue more work.

## Dependencies
Depends on an external `ResizableArray` module for both the outer bucket array and each bucket stack.

## Integration points
`LRijkstraCore.ml` uses this queue to process facts in nondecreasing word-length order, which is effectively Dijkstra-style priority scheduling.

## Risks
Efficiency relies on priorities being small and mostly monotone; very sparse high priorities can force large resizes and linear scans. The queue is mutable and not thread-safe.

## Test/build signals
Indirectly validated by `LRijkstraCore` progress and memory behavior. Bugs here would manifest as misordered exploration or hangs in analysis.
