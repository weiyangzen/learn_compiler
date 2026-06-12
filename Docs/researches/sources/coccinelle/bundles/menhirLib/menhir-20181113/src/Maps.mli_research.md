# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Maps.mli

## Purpose
Publishes Menhir's map abstraction and adapter surface.

## Important APIs/data structures
Exports the three map signatures and the five adapter functors from `Maps.ml`.

## Control flow
No implementation logic is present, but the interface signals how callers can translate between persistent, imperative, array-backed, and hash-backed storage styles.

## Dependencies
Depends on `Map.OrderedType` and `Hashtbl.HashedType` in functor parameters.

## Integration points
This module is a shared utility layer for analyses and memoization code that want map polymorphism.

## Risks
The signatures alone do not reveal singleton-state behavior in `ImperativeMapsToImperativeMap`, so that subtlety lives in the implementation.

## Test/build signals
Functor application and client compilation are the primary signals.
