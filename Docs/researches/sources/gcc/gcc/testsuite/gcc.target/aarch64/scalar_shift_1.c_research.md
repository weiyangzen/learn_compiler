# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/scalar_shift_1.c

## Purpose
- AArch64 target-specific test coverage for `scalar_shift_1.c`; the source comment describes it as test_lshift_left_sisd_di: ... shl\t(d[0-9]+), d[0-9]+, 8 ushl\td[0-9]+, \1, d[0-9]+ .... It centers on top-level functions `test_lshift_left_sisd_di`, `test_lshift_left_sisd_si`, `test_lshift_right_sisd_di`, `test_lshift_right_sisd_si`, and others; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_lshift_left_sisd_di`, `test_lshift_left_sisd_si`, `test_lshift_right_sisd_di`, `test_lshift_right_sisd_si`, `test_ashift_right_sisd_di`, `test_ashift_right_sisd_si`, `test_lshift_left_int_di`, `test_lshift_left_int_si`, `test_lshift_right_int_di`, `test_lshift_right_int_si`, and additional helpers
- Referenced external or forward-declared functions: `abort`, `force_simd_di`, `force_simd_si`, `CHECK`
- Macro-level contract: `#define force_simd_di(v) asm volatile ("mov %d0, %1.d[0]" :"=w" (v) :"w" (v) :)`; `#define force_simd_si(v) asm volatile ("mov %s0, %1.s[0]" :"=w" (v) :"w" (v) :)`; `#define CHECK(var,val) \`

## Control Flow
- Function flow is mostly straight-line with 1 conditional branch, 1 explicit loop; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fno-inline -save-temps" }`
- Referenced call targets or helper APIs: `abort`, `force_simd_di`, `force_simd_si`, `CHECK`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-O2 -fno-inline -save-temps" }`; `{ dg-final { check-function-bodies " " "" "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
- The source contains 13 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
