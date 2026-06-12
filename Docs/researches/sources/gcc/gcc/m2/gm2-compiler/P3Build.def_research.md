# Research: sources/gcc/gcc/m2/gm2-compiler/P3Build.def

## Purpose
`P3Build` exposes the pass-3 parser entry point with error recovery. It is the final numbered parser stage in the listed multi-pass sequence.

## Important APIs/data structures
The only exported symbol is `CompilationUnit() : BOOLEAN`.

## Control flow
The driver invokes `CompilationUnit` once pass-3 state is active and uses the boolean result as the gate into subsequent hidden, code-generation, or error passes. The interface matches the other parser entry modules exactly.

## Dependencies
There are no explicit imports. Hidden dependencies are the pass-3 grammar actions and the `P3SymBuild` implementation.

## Integration points
This module integrates with `M2Pass`, `P3SymBuild`, and the rest of the front-end pass scheduler.

## Risks
Like the other `P*Build` modules, the boolean success contract is intentionally coarse. Callers must still expect semantic or code-generation failures after a recoverable pass-3 parse.

## Test/build signals
The strongest signal is interface consistency across all parser passes. Validation should verify that pass 3 accepts valid input, recovers from local errors, and leaves enough state for its semantic builders to complete.
