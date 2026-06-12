# Research: sources/gcc/gcc/testsuite/gcc.dg/licm-self-write-partial-alias.c

## Purpose
This testcase runs compiled code from `licm-self-write-partial-alias.c` to validate the generated behavior at execution time. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise.

## Important APIs/Data Structures
- function `main(void)`

## Control Flow
- Primary flow centers on `main`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- The executed path uses GCC builtins `__builtin_abort`, `__builtin_memmove`, tying the behavior to GCC-specific lowering.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2" }`, which enables the pass, dump stream, or target mode under test.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- Primary mode signal: `{ dg-do run }`.
- Build configuration signal: `{ dg-options "-O2" }`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
