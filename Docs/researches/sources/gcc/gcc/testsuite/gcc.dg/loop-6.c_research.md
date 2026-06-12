# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-6.c

## Purpose
This testcase runs compiled code from `loop-6.c` to validate the generated behavior at execution time. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise.

## Important APIs/Data Structures
- top-level declaration `static float tfcos12[3];`
- top-level declaration `int g;`
- GCC attribute usage `__attribute__((noinline))`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.

## Dependencies
- Harness mode comes from `{ dg-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -funroll-all-loops" }`, which enables the pass, dump stream, or target mode under test.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- Primary mode signal: `{ dg-do run }`.
- Build configuration signal: `{ dg-options "-O2 -funroll-all-loops" }`.
