# Research: sources/gcc/gcc/m2/gm2-compiler/P0SyntaxCheck.def

## Purpose
`P0SyntaxCheck` exposes the pass-0 parser entry point with error recovery. It answers whether the input is syntactically sound enough to continue into later passes.

## Important APIs/data structures
The interface is deliberately minimal: `CompilationUnit() : BOOLEAN`. There are no exported types or state variables.

## Control flow
A driver sets the compiler to pass 0, invokes `CompilationUnit`, and branches on the returned boolean to decide whether future passes are allowed to proceed. The comment makes the continuation criterion explicit: "correct enough to parse in future passes."

## Dependencies
No explicit imports are exposed. The practical dependencies are the lexer, parser tables/grammar, and error-recovery logic hidden in the implementation.

## Integration points
This module is the front edge of the multi-pass parser pipeline and is likely paired with `P0SymBuild` activity and `M2Pass` state management.

## Risks
A single boolean return hides a lot of nuance. If callers treat "recoverable enough" as "fully correct," later passes may see malformed structures and report secondary errors.

## Test/build signals
The principal signal is the success/failure gate for the rest of the pipeline. Good validation includes both clean parses and recovery cases that still return `TRUE` for continued analysis.
