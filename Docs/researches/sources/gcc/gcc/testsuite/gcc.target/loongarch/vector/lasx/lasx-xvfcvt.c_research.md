# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcvt.c

## Purpose
This file is a hand-written LASX runtime correctness test for cross-width floating-point conversion intrinsics. It validates `__lasx_xvfcvt_h_s` and `__lasx_xvfcvt_s_d` by constructing input vectors lane-by-lane, invoking the intrinsic, and comparing the produced bit patterns against hard-coded expected results.

## Important APIs/data structures
- `__lasx_xvfcvt_h_s(__m256, __m256)`: converts packed single-precision values into half-precision results stored in a `__m256i` container.
- `__lasx_xvfcvt_s_d(__m256d, __m256d)`: converts packed double-precision values into single-precision results stored in `__m256`.
- `__m256i`, `__m256`, `__m256d`: 256-bit LASX vector carriers used as integer, float, and double views of the same raw bits.
- `ASSERTEQ_64` and `ASSERTEQ_32` from `simd_correctness_check.h`: compare vector outputs by raw 64-bit or 32-bit lanes.
- Direct pointer casts such as `*((int *)&__m256_op0[i]) = ...`: the test’s main mechanism for seeding exact IEEE-754 bit patterns.

## Control flow
`main` is a linear sequence of test cases with no loops or helpers. The first block of the file repeatedly exercises `__lasx_xvfcvt_h_s`, covering all-zero inputs, repeated patterns, all-ones inputs, and mixed sign/exponent payloads that stress half-precision rounding and saturation behavior. The second block switches to `__lasx_xvfcvt_s_d`, again using explicit bit patterns to probe narrowing from double to float. Each case follows the same pattern: initialize inputs, initialize expected output, call one intrinsic, assert equality, then move to the next case. The program exits with `return 0`.

## Dependencies
- `../simd_correctness_check.h` for assertion macros and test failure plumbing.
- `<lasxintrin.h>` for the LASX intrinsic declarations and vector types.
- DejaGnu directive `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */`, which requests LASX code generation, suppresses warnings, and disables strict-aliasing assumptions that would otherwise make the pointer-punning setup unsafe under optimization.

## Integration points
This source fits into GCC’s LoongArch LASX testsuite as an executable runtime check. It depends on the LASX builtin lowering path, the target headers exposing the intrinsic prototypes, and the shared correctness-check header used by sibling vector tests. The raw-bit expected values make it sensitive to backend codegen, intrinsic semantic definitions, and any changes to how the testsuite compiles alias-heavy vector setup code.

## Risks
- The test is intentionally brittle to semantic changes: any backend change in NaN handling, rounding, denormal treatment, or lane ordering will flip exact bit comparisons.
- The repeated pointer punning relies on `-fno-strict-aliasing`; removing that flag could make the setup undefined from the compiler’s perspective.
- Several scratch scalar variables are unused boilerplate inherited from the test template. They do not affect behavior, but they can hide truly accidental dead state when reviewing edits.
- Because the file hard-codes expected encodings instead of deriving them, maintaining it requires external knowledge of LASX conversion semantics.

## Test/build signals
- Build signal: the file must compile with `-mlasx`, so it specifically exercises LASX-enabled LoongArch builds.
- Runtime signal: success requires every `ASSERTEQ_64` and `ASSERTEQ_32` comparison to match exact lane bits.
- Coverage signal: both intrinsics under test are exercised across zero, negative, repeated, and mixed-value cases rather than only nominal inputs.
- Infrastructure signal: the existence of `main` and runtime assertions indicates this is intended as an executable testsuite case, not just a compile-only probe.
