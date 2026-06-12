# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/directive-1.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite stresses parser recovery around comma-separated or malformed OpenMP directives. It uses `directive-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `threadprivate`, `declare`, `allocate`, `critical`, `flush`, `depobj`. Local helper/API symbols: `foo`, `f1`, `f2`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `threadprivate`, `declare`, `allocate`, `critical`, `flush`, `depobj`, then check 11 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-Wno-deprecated-openmp"`. Target-oriented cases also depend on GCC's OpenMP offloading semantic analysis even when offloading is disabled or not executed. Files expecting `sorry, unimplemented` messages depend on current front-end feature-gating rather than runtime support.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
The file encodes 11 expected `dg-error` diagnostics. Feature-status expectations add 1 `dg-message` checks. Build flags of interest: `"-Wno-deprecated-openmp"`.
