# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Memoize.mli

## Purpose
Defines the public memoization interface and the available back-end functors.

## Important APIs/data structures
Exports `MEMOIZER`, `IMPERATIVE_MAP`, and the constructors `Make`, `MakeViaMap`, `MakeViaHashtbl`, and `Int`.

## Control flow
The contract is straightforward: given a function, return a memoized function over a fixed key type.

## Dependencies
Depends on `Map.OrderedType` and `Hashtbl.HashedType` for specialized instantiations.

## Integration points
Lets other Menhir modules select a memo-table strategy without depending on implementation details.

## Risks
The interface cannot express cache lifetime or exception semantics, so callers must understand those from the implementation.

## Test/build signals
Signature conformance and downstream runtime behavior are the relevant signals.
