# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmul_elem_1.c

## Purpose
- Test the vmul_n_f64 AArch64 SIMD intrinsic. The file is executed as a `run` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `void check_v2sf(float32_t elemA, float32_t elemB), void check_v4sf(float32_t elemA, float32_t elemB, float32_t elemC, float32_t elemD), void check_v2df(float64_t elemdC, float64_t elemdD), void check_v2si(int32_t elemsA, int32_t elemsB), void check_v2si_unsigned(uint32_t elemusA, uint32_t elemusB), void check_v4si(int32_t elemsA, int32_t elemsB, int32_t elemsC, int32_t elemsD), plus 6 more generated entry points`.
- Key intrinsics/builtins under test include `abort`, `vld1_f32`, `vst1_f32`, `vmul_n_f32`, `volatile`, `vld1q_f32`, `vst1q_f32`, `vmulq_n_f32`, `vld1q_f64`, `vst1q_f64`, plus 25 additional calls.
- Macro scaffolding drives coverage through `A`, `B`, `C`, `D`, `AD`, `BD`, `CD`, `DD`, plus 24 more macros.

## Control Flow
- The main dynamic behavior is loop-based, with 44 explicit `for` loop(s) driving vector or element-wise checks.
- The file uses 44 explicit conditional guard(s) to detect overflow cases, compare results, or trigger failure paths.
- Runtime tests execute from `main`, build expected vectors/scalars, compare actual results, and call `abort()` on mismatch.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.
- Runtime validation also depends on the C library `abort()` symbol being available in the test harness.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.
- `dg-do run` cases additionally integrate with the execution harness, so both code generation and runtime semantics must remain stable.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.
- Runtime comparisons can mask edge cases not explicitly instantiated; this is especially relevant for NaN behavior, rounding modes, and signed overflow boundaries.
- Heavy macro expansion makes failures harder to localize because many generated functions share the same structural template.

## Test/Build Signals
- `dg-do run` is the primary mode signal.
- Build flags encoded in the test are `-O2 --save-temps`.
- Post-build validation uses `scan-assembler-times "fmul\tv\[0-9\]+\.2s, v\[0-9\]+\.2s, v\[0-9\]+\.s\\\[0\\\]" 2`, `scan-assembler-times "fmul\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.s\\\[0\\\]" 4`, `scan-assembler-times "fmul\tv\[0-9\]+\.2d, v\[0-9\]+\.2d, v\[0-9\]+\.d\\\[0\\\]" 2`, `scan-assembler-times "\tmul\tv\[0-9\]+\.2s, v\[0-9\]+\.2s, v\[0-9\]+\.s\\\[0\\\]" 4`, plus 3 more final checks.
- Runtime correctness is signaled by reaching process exit without calling `abort()`.
