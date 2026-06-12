# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_cne_s.c

## Purpose
This file is a composite LASX not-equal compare regression test. While the name points to `cne_s`, the file covers `__lasx_xvfcmp_cne_s`, `__lasx_xvfcmp_cune_s`, `__lasx_xvfcmp_cne_d`, and `__lasx_xvfcmp_cune_d`, checking both ordered and unordered-aware not-equal semantics for single- and double-precision vectors.

## Important APIs/Data Structures
- `__m256`, `__m256d`, and `__m256i` are the operand/result vector types.
- Compare intrinsics under test are `__lasx_xvfcmp_cne_s`, `__lasx_xvfcmp_cune_s`, `__lasx_xvfcmp_cne_d`, and `__lasx_xvfcmp_cune_d`.
- `ASSERTEQ_64` validates lane mask results.
- The file writes fixtures via raw integer stores, allowing exact control over comparison inputs.
- Result masks are encoded as packed all-ones/all-zeros lane values inside `__m256i_result`.

## Control Flow
- `main()` is a long, linear sequence of independent compare scenarios.
- The first portion covers ordered single-precision not-equal.
- The next portion moves into unordered-or-not-equal single-precision cases.
- The latter half repeats the same pattern for double precision.
- Each scenario writes operands and expected mask, invokes one intrinsic, checks with `ASSERTEQ_64`, and advances.

## Dependencies
- `../simd_correctness_check.h` for the assertion macro.
- `<lasxintrin.h>` for LASX vectors and compare intrinsics.
- LASX-enabled LoongArch compiler configuration with `-fno-strict-aliasing`.

## Integration Points
- Sits in the GCC LoongArch LASX target testsuite alongside other compare condition files.
- Provides broad regression coverage for equality-adjacent condition codes, especially the distinction between ordered not-equal and unordered-aware not-equal.
- Common fixture layout and line-based assertions make harness output consistent with sibling tests.

## Risks
- The file’s actual scope is much wider than its name, which can obscure which compare mode is responsible for a failure.
- The large number of cases increases copy-paste drift risk between ordered/unordered and single/double sections.
- Because many inputs are opaque bit patterns, semantic intent is not self-documenting.
- Composite coverage is efficient but reduces fault isolation when one intrinsic or precision fails.

## Test/Build Signals
- Build signal: `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: 47 assertion sites were counted, with intrinsic counts of 12 `cne_s`, 12 `cune_s`, 9 `cne_d`, and 11 `cune_d`.
- Behavioral signal: expected outputs include partial-lane masks, demonstrating the file checks mixed true/false vectors rather than only uniform cases.
- Completion signal: pass requires all `ASSERTEQ_64` calls to succeed and `main` to return `0`.
