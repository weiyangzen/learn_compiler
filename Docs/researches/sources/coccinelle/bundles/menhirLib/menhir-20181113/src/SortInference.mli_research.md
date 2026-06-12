# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/SortInference.mli

## Purpose
This interface defines the sort-inference result used to type-check parameterized grammars and drive later specialization.

## Important APIs/Data Structures
- `type sorts = sort StringMap.t` maps terminal and nonterminal names to ground sorts from `GroundSort`.
- `infer : grammar -> sorts` performs inference and rejects ill-sorted grammars.

## Control Flow
The interface implies a single-pass external use: call `infer` on a parsed grammar, then pass the returned environment to consumers such as selective expansion. Failures are reported by exception through Menhir's standard error mechanism rather than via an explicit result type.

## Dependencies
It opens `Syntax` and `GroundSort`, exposing Menhir's grammar AST and canonical ground-sort representation.

## Integration Points
This signature is the bridge between the parameterized syntax front-end and expansion/safety analyses. Its `sorts` type is imported by `SelectiveExpansion.mli`.

## Risks
Because only ground sorts are returned, clients cannot inspect unresolved variables; that is intentional, but it means all ambiguity must be resolved or grounded inside the implementation.

## Test/Build Signals
Interface-level tests should verify that successful inference returns only `GroundSort` values and that ill-sorted grammars fail before any expansion or backend generation occurs.
