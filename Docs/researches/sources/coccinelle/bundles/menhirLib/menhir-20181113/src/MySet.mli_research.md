# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/MySet.mli

## Purpose
Defines the intentionally small public set interface used by Menhir analyses.

## Important APIs/data structures
`Make(Ord)` exposes abstract `t`, element type `elt`, and only `empty`, `add`, `find`, and `iter`.

## Control flow
No executable logic appears here, but the narrow interface communicates that callers use the set mainly for deduplication, lookup, and traversal.

## Dependencies
Depends on `Map.OrderedType`.

## Integration points
Suitable for clients like `LRijkstraCore` that need persistent sets with deterministic ordering and the implementation-specific physical-identity behavior from `MySet.ml`.

## Risks
The interface does not advertise the physical-sharing guarantee, so some important client assumptions remain implicit.

## Test/build signals
Compilation and correct client deduplication are the effective signals.
