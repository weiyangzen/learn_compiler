# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/extq_f64_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `extq_f64_1.c`; the source comment describes it as test the `vextq_f64' AArch64 SIMD intrinsic.. It centers on top-level functions `test_vextq_f64_1`, `main`; key operations through `vextq_f64`, `vld1q_f64`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_vextq_f64_1`, `main`
- Referenced external or forward-declared functions: `abort`, `vextq_f64`
- Important data types: `float64x2_t`
- Compiler builtins or ACLE intrinsics under test: `vextq_f64`, `vld1q_f64`

## Control Flow
- Function flow is mostly straight-line with 1 conditional branch, 1 explicit loop; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Direct includes: `arm_neon.h`, `stdio.h`
- Harness-supplied build flags: `{ dg-options "-save-temps -O3 -fno-inline" }`
- Referenced call targets or helper APIs: `abort`, `vextq_f64`, `vld1q_f64`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-save-temps -O3 -fno-inline" }`; `{ dg-final { scan-assembler-times "ext\[ \t\]+\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?#\[0-9\]+\(?:.8\)?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times "ext\[ \t\]+\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\], ?#\[0-9\]+\(?:.8\)?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 1 } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
