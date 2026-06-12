# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/scalar-vca.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `scalar-vca.c`; the source comment describes it as inhibit optimization of our linear test loop.. It centers on top-level functions `TEST`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `TEST`
- Referenced external or forward-declared functions: `abort`, `fabsf`, `fabs`
- Macro-level contract: `#define NUM_TESTS 8`; `#define TEST(TEST, CMP, SUFFIX, WIDTH, F) \`

## Control Flow
- Function flow is mostly straight-line with 4 conditional branches, 3 explicit loops, 2 inline-assembly sites; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O3 --save-temps" }`
- Referenced call targets or helper APIs: `abort`, `fabsf`, `fabs`, `_t`, `F`, `WIDTH`, `main`, `test_fcages_float32_t`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O3 --save-temps" }`; `{ dg-final { scan-assembler "facge\\ts\[0-9\]+, s\[0-9\]+, s\[0-9\]+" } }`; `{ dg-final { scan-assembler "facge\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" } }`; `{ dg-final { scan-assembler "facgt\\ts\[0-9\]+, s\[0-9\]+, s\[0-9\]+" } }`; `{ dg-final { scan-assembler "facgt\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" } }`
- Post-build validation relies on: `{ dg-final { scan-assembler "facge\\ts\[0-9\]+, s\[0-9\]+, s\[0-9\]+" } }`; `{ dg-final { scan-assembler "facge\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" } }`; `{ dg-final { scan-assembler "facgt\\ts\[0-9\]+, s\[0-9\]+, s\[0-9\]+" } }`; `{ dg-final { scan-assembler "facgt\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
