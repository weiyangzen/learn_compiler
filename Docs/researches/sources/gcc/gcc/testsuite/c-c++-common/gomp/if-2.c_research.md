# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/if-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite validates `if` clause modifiers on different OpenMP constructs. It uses `if-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `parallel`, `task`, `simd`, `taskloop`, `target`, `for`, `cancel`. Local helper/API symbols: `foo`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `parallel`, `task`, `simd`, `taskloop`, `target`, `for`, `cancel`, then check 19 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fopenmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 19 expected `dg-error` diagnostics. Build flags of interest: `"-fopenmp"`.
