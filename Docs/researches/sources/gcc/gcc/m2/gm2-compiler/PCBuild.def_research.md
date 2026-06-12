# Research: sources/gcc/gcc/m2/gm2-compiler/PCBuild.def

## Purpose
`PCBuild` exposes the parser entry point for pass C, another recoverable parse stage in the GNU Modula-2 front end. The name and the overall pass architecture suggest a specialized or compatibility-oriented parse phase after the numbered passes.

## Important APIs/data structures
The interface exports only `CompilationUnit() : BOOLEAN`.

## Control flow
A driver selects the pass-C state and invokes `CompilationUnit`, then uses the boolean result to decide whether later processing can continue. The contract mirrors `P0Build`, `P1Build`, `P2Build`, and `P3Build`.

## Dependencies
There are no explicit imports. Hidden dependencies include the pass-C grammar/semantic hooks and shared parser infrastructure.

## Integration points
This module integrates with `M2Pass` and the front-end driver. Its precise semantic role is not exposed in the definition file, but it clearly fits into the same pass framework as the numbered stages.

## Risks
The biggest risk is ambiguity of intent: the interface does not explain what distinguishes pass C from the other passes, so callers must already know when it is appropriate to run. As with the other parser entry points, boolean success alone does not guarantee later-phase correctness.

## Test/build signals
The consistent `CompilationUnit` signature is the main structural signal. Validation should ensure pass-C invocation participates cleanly in the same error-recovery and continuation model as the other parser passes.
