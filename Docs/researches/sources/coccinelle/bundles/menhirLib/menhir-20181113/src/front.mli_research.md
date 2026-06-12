# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/front.mli

## Purpose
Defines the public output of the front-end pipeline: a normalized grammar and a flag describing whether semantic actions were type-checked by OCaml.

## Important APIs/Data Structures
- `val grammar : UnparameterizedSyntax.grammar`.
- `val ocaml_types_have_been_checked : bool`.

## Control Flow
The interface exposes only final products, which implies the heavy front-end pipeline runs as implementation-side initialization.

## Dependencies
The signature depends on `UnparameterizedSyntax.grammar`.

## Integration Points
`Grammar.ml` and other downstream modules import this module to obtain the single finalized grammar instance.

## Risks
The global-value design makes it difficult to host multiple front-end runs in one process. The boolean contract is also narrower than “types are known”, as the comments explicitly note.

## Test/Build Signals
Compilation checks the exported value types; runtime confidence comes from successful end-to-end grammar processing.
