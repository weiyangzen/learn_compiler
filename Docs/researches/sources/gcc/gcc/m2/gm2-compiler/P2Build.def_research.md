# Research: sources/gcc/gcc/m2/gm2-compiler/P2Build.def

## Purpose
`P2Build` exposes the pass-2 parser entry point with error recovery. This pass is the parser front for deeper type/value/procedure construction work done by pass-2 semantic actions.

## Important APIs/data structures
As with the other pass entry modules, the public surface is only `CompilationUnit() : BOOLEAN`.

## Control flow
The compiler invokes `CompilationUnit` during pass 2 and decides, from the boolean result, whether it has enough well-formed structure to continue into later passes. The uniform interface suggests the same driver pattern as passes 0, 1, 3, and C.

## Dependencies
No imports are exposed here. Hidden dependencies include the pass-2 grammar, semantic-action hooks, and pass-state management.

## Integration points
`P2Build` is paired most directly with `P2SymBuild` and the pass controller in `M2Pass`.

## Risks
Because pass 2 likely performs substantial semantic construction, recovery quality matters. Returning `TRUE` on partially recovered input still leaves later passes exposed to secondary failures if callers over-trust the result.

## Test/build signals
The main signal is continuity with the rest of the multi-pass pipeline. Validation should cover successful pass-2 parsing on valid inputs and graceful recovery on malformed ones.
