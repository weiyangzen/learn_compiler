# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/codeBits.mli

## Purpose
This interface exposes the small IL-building toolkit shared by Menhir’s code generators.

## Important APIs/Data Structures
- It exports constructors and helpers for tuples, conditional lists, types, let forms, constants, naming conventions, interface-to-structure conversion, constrained module types, and functor application.
- The surface is intentionally broad because these are the backend’s core combinators.

## Control Flow
The functions are all pure, expression-building helpers; callers combine them to synthesize larger IL fragments.

## Dependencies
It opens `IL` and therefore reuses its AST types directly.

## Integration Points
This signature underpins `action`, `codePieces`, `codeBackend`, and any other backend-side IL construction.

## Risks
Because the helpers are low level and pervasive, any contract change would have wide-reaching effects on generated code shape and backend typing.

## Test/Build Signals
Conformance tests should focus on representative compositions: nested `blet`/`eletand`, type schemes, and module-type construction with `with_types`.
