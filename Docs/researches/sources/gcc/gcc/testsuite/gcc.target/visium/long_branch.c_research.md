# Research: sources/gcc/gcc/testsuite/gcc.target/visium/long_branch.c

## Purpose
This assemble-only stress test verifies that the Visium assembler/backend can handle long backward branch distances created by macro-expanded code. The unoptimized `bar` variant also provides a large conditional block for non-optimized builds.

## Important APIs/Data Structures
The file defines `foo()` and, when `__OPTIMIZE__` is not set, `bar(int)`. Its important 'data structures' are really the `ONE`, `TEN`, `HUN`, `THO`, and `TTH` macros, which expand into a very large basic block.

## Control Flow
`foo` labels `start`, expands a huge block of side-effecting increments, clobbers `r28` with empty inline assembly, and jumps back to `start`. In non-optimized mode, `bar` conditionally executes the same oversized block.

## Dependencies
There are no library dependencies. The file relies on Visium assembly support for long branches and on the single DejaGnu directive `/* { dg-do assemble } */`.

## Integration Points
This test reaches below normal optimization quality checks and stresses raw branch range handling in the target toolchain. It is relevant anywhere large generated functions or repeated macro expansions might overflow short-branch encodings.

## Risks
Because it is size-driven, the test can be affected by assembler relaxation behavior, optimization level, or even macro expansion changes that alter final code distance. It also intentionally behaves differently when `__OPTIMIZE__` is unset.

## Test/Build Signals
The main signal is successful assembly; there are no final mnemonic scanners. If the toolchain mishandles long branches, this file should fail during assembly rather than at runtime.
