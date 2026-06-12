# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/int_comparisons_2.c

## Purpose
- AArch64 target-specific test coverage for `int_comparisons_2.c`; the source comment describes it as stops the test_xxx methods being inlined into main, thus preventing constant propagation.. It centers on top-level functions `main`.

## Important APIs/Data Structures
- Defined entry points: `main`
- Referenced external or forward-declared functions: `abort`, `CHECK4`, `CHECK8`, `CHECK16`, `TEST2`, `TEST4`, `TEST8`, `TEST16`
- Macro-level contract: `#define CHECK2(R0, R1) if (res[0] != R0 || res[1] != R1) abort ()`; `#define TEST2(BASETYPE, SUFFIX, RESTYPE, ST1_SUFFIX) { \`; `#define CHECK4(T, R0, R1, R2, R3) \`; `#define TEST4(BASETYPE, SUFFIX, RESTYPE, ST1_SUFFIX) { \`; `#define CHECK8(T, R0, R1, R2, R3, R4, R5, R6, R7) \`; `#define TEST8(BASETYPE, SUFFIX, RESTYPE, ST1_SUFFIX) { \`; additional macros omitted

## Control Flow
- Function flow is mostly straight-line with 3 conditional branches; test success is determined by compile results or emitted code shape rather than rich runtime state.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Direct includes: `int_comparisons.x`
- Harness-supplied build flags: `{ dg-options "-O2 -fno-inline" }`
- Referenced call targets or helper APIs: `abort`, `SUFFIX`, `ST1_SUFFIX`, `CHECK2`, `CHECK4`, `CHECK8`, `CHECK16`, `TEST2`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O2 -fno-inline" }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
