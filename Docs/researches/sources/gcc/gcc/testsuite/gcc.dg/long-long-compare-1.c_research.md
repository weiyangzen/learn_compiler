# Research: sources/gcc/gcc/testsuite/gcc.dg/long-long-compare-1.c

## Purpose
This testcase runs compiled code from `long-long-compare-1.c` to validate the generated behavior at execution time. It captures a front-end parsing or semantic corner case rather than implementing meaningful application logic.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `Problem noticed on SH for DImode comparison with constants. { dg-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O0" }`, which enables the pass, dump stream, or target mode under test.
- External functions `abort`, `exit` must resolve from the runtime or companion translation units.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- Primary mode signal: `Problem noticed on SH for DImode comparison with constants. { dg-do run }`.
- Build configuration signal: `{ dg-options "-O0" }`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
