# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Maps.ml

## Purpose
Provides adapters between persistent maps, imperative maps, arrays, and hash tables so other Menhir components can abstract over storage style.

## Important APIs/data structures
Defines three signatures: `PERSISTENT_MAPS`, `IMPERATIVE_MAPS`, and `IMPERATIVE_MAP`. Functors include `PersistentMapsToImperativeMaps`, `ImperativeMapsToImperativeMap`, `ArrayAsImperativeMaps`, `HashTableAsImperativeMaps`, and `TrivialHashedType`.

## Control flow
Most logic is thin delegation. Persistent maps are wrapped in refs to behave imperatively. `ImperativeMapsToImperativeMap` closes over a global mutable map instance and exposes `set/get`. `ArrayAsImperativeMaps` uses `option array` storage with `None` as absence. `HashTableAsImperativeMaps` specializes `Hashtbl.Make` to the expected argument order.

## Dependencies
Uses `Map`, `Hashtbl`, and standard arrays.

## Integration points
`Fix.ml` and `FixSolver.ml` depend on the imperative map contract. `Memoize.ml` offers a similar adapter pattern for memo tables, so this module forms part of Menhir's small mutable-infrastructure layer.

## Risks
`ImperativeMapsToImperativeMap` stores state in a module-level singleton `m`, so every use of the functor instance shares one table. That is convenient but surprising if callers expect multiple independent maps.

## Test/build signals
Correctness is mostly structural and exercised through clients like fixed-point solvers. Type mismatch or reversed `Hashtbl` argument order would be caught quickly in those consumers.
