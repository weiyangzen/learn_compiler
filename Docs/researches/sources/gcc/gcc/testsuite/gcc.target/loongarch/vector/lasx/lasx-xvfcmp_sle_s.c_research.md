# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_sle_s.c

## Purpose
This test verifies LASX less-than-or-equal comparisons for floating-point vectors. It covers the ordered forms `__lasx_xvfcmp_sle_s` and `__lasx_xvfcmp_sle_d`, and it also checks the unordered-or-less-or-equal variants `__lasx_xvfcmp_sule_s` and `__lasx_xvfcmp_sule_d`.

## Important APIs and Data Structures
- `__lasx_xvfcmp_sle_s` and `__lasx_xvfcmp_sle_d` generate masks for ordered `<=` comparisons.
- `__lasx_xvfcmp_sule_s` and `__lasx_xvfcmp_sule_d` generate masks for unordered-or-`<=` comparisons.
- `ASSERTEQ_64` validates `__m256i_out` against `__m256i_result`.
- The test uses `__m256` and `__m256d` as manually packed bit-pattern containers rather than typed arithmetic vectors.

## Control Flow
The program runs as a sequence of independent test blocks. The initial region exercises `_sle_s`, then later blocks move into `_sule_s`, followed by `_sle_d` and `_sule_d` cases near the end. Each block writes inputs lane-by-lane, sets a full-width expected mask, performs the intrinsic call, and immediately asserts correctness before continuing.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu `dg-options` specifying `-mlasx`, warning suppression, and `-fno-strict-aliasing`

## Integration Points
The file integrates with GCC's LoongArch target tests as a semantic mask check for compare builtins. It crosses both width dimensions and both ordered/unordered `<=` predicate families, so it touches the compiler's builtin declarations, type checking, backend predicate mapping, and SIMD test harness reporting.

## Risks
- Ordered and unordered variants share the same file, so failures require extra inspection to isolate which predicate encoding regressed.
- The test shape depends on raw bit-pattern knowledge; reviewers must infer the intended floating-point interpretation from hexadecimal constants.
- Because there is no structural abstraction, updating one compare family without mirroring the companion family is easy to do incorrectly.

## Test and Build Signals
- Build signal: compilation requires LASX-enabled configuration because of `-mlasx`.
- Runtime signal: 33 `ASSERTEQ_64` checks are present across `_sle_*` and `_sule_*`.
- End signal: successful execution returns `0` after all mask comparisons pass.
