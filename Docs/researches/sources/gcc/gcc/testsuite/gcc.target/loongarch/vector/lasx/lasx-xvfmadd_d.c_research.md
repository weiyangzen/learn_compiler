# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfmadd_d.c

## Purpose
This file validates double-precision fused multiply-add and fused multiply-subtract behavior for LASX through `__lasx_xvfmadd_d` and `__lasx_xvfmsub_d`. It checks exact lane results across zeros, all-ones patterns, mixed payloads, and sign-sensitive cases.

## Important APIs/data structures
- `__lasx_xvfmadd_d(__m256d, __m256d, __m256d)`: fused multiply-add on double lanes.
- `__lasx_xvfmsub_d(__m256d, __m256d, __m256d)`: fused multiply-subtract on double lanes.
- `__lasx_xvpickve2gr_wu(__m256i, imm)`: a scalar extraction helper used once in the file; the result is not used in assertions, so it acts more like an incidental intrinsic-presence probe than part of the arithmetic test.
- `__m256d` and `__m256i`: vector carriers for operands and outputs.
- `ASSERTEQ_64`: exact lane validator.

## Control flow
The file’s `main` is split into two major phases. The first phase repeatedly tests `xvfmadd_d`, with many cases where one multiplicand is zero so the expected result should collapse to the addend, plus cases that intentionally use nontrivial bit patterns to stress sign and exceptional handling. Midway through, the file performs one `__lasx_xvpickve2gr_wu` extraction without checking its value. The second phase moves to `xvfmsub_d` and repeats the same structure for fused subtract semantics. Every arithmetic case is standalone: initialize three vectors, initialize expected result, call intrinsic, assert exact equality.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu compile options `-mlasx -w -fno-strict-aliasing`

## Integration points
This file touches a deeper part of the backend than simple conversion tests because fused operations are sensitive to operand ordering, sign rules, exceptional values, and whether the compiler emits the intended fused instruction rather than a decomposed sequence. The single stray `xvpickve2gr_wu` call also means the file lightly depends on scalar extraction support from the same intrinsic header.

## Risks
- Many cases use abnormal or non-canonical bit patterns, so exact outcomes may depend on how the backend and hardware define fused behavior for special values.
- The unasserted `xvpickve2gr_wu` call is a maintenance smell: it can hide dead code or suggest intended coverage that is not actually validated.
- Because the file often uses zeros for one operand, it is stronger at checking operand routing and sign rules than at checking numerically difficult fused-rounding scenarios.

## Test/build signals
- Build signal: LASX fused floating intrinsics must parse and compile successfully.
- Runtime signal: both fused add and fused subtract paths are covered with exact 64-bit lane assertions.
- Semantic signal: cases where zero multiplicands should preserve the addend/subtrahend make it easier to catch operand-order bugs in the backend expansion.
