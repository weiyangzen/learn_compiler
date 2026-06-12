# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LowIntegerPriorityQueue.mli

## Purpose
Defines the public API for the low-integer mutable priority queue.

## Important APIs/data structures
Keeps `'a t` abstract and exports creation, insertion, removal, emptiness/cardinality inspection, and a draining iterator `repeat`.

## Control flow
The callback-based `repeat` explicitly permits the consumer to enqueue additional work while draining, which is the intended event-loop style.

## Dependencies
No explicit dependencies in the signature.

## Integration points
Analysis code such as `LRijkstraCore` can depend on this small API without exposing the resizable-array implementation.

## Risks
The signature does not say anything about priority bounds or complexity, so callers must already know the data structure's niche.

## Test/build signals
Build success and correct consumer scheduling are the main signals.
