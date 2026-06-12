# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/codeBackend.mli

## Purpose
This interface exposes the code-based backend as a functor producing an IL program.

## Important APIs/Data Structures
- `module Run (T : sig end) : sig val program : IL.program end` is the complete public surface.

## Control Flow
Callers instantiate the functor for side-effect-free code generation, then consume `program` through later printer/inliner stages.

## Dependencies
It depends on the `IL.program` type but hides all backend internals.

## Integration Points
`back.ml` is the immediate consumer and passes the produced program through `Inliner.inline` before printing.

## Risks
The minimalist signature means all important invariants are implicit. Any change to generated helper naming, environment shape, or calling conventions remains unobservable except through the emitted IL.

## Test/Build Signals
Interface-level validation is simple: the functor must instantiate successfully in a fully analyzed grammar environment and return a printer-consumable `IL.program`.
