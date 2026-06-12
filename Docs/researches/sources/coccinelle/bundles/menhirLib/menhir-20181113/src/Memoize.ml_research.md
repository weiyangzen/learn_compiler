# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Memoize.ml

## Purpose
Supplies generic memoization combinators over caller-chosen mutable map implementations.

## Important APIs/data structures
Defines `MEMOIZER`, a low-level `IMPERATIVE_MAP` signature, and the functors `Make`, `MakeViaMap`, `MakeViaHashtbl`, plus a ready-made `Int` memoizer.

## Control flow
`Make.memoize` allocates a table once, then wraps a function so each call first attempts `find`; on `Not_found`, it computes, stores, and returns the value. The specialized functors instantiate this logic with either ref-backed persistent maps or standard hash tables.

## Dependencies
Uses `Map.Make`, `Hashtbl.Make`, and standard exception-based lookup style.

## Integration points
This is reusable infrastructure for analyses that benefit from pure-function caching without committing to a specific backing store.

## Risks
Caching is unbounded and process-local. The design assumes `Not_found` is the absence signal and does not distinguish computation failures from lookup failures if the wrapped function itself raises `Not_found`.

## Test/build signals
There are no local tests. Indirect signs are reduced recomputation and stable behavior in callers using memoization.
