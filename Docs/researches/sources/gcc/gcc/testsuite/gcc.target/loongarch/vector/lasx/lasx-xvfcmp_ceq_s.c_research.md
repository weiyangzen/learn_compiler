# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_ceq_s.c

## Purpose
This file is a large composite equality-comparison regression test for LASX floating-point compares. Although named `ceq_s`, it covers four related compare intrinsics: `__lasx_xvfcmp_ceq_s`, `__lasx_xvfcmp_cueq_s`, `__lasx_xvfcmp_ceq_d`, and `__lasx_xvfcmp_cueq_d`. The source checks lane-wise compare masks for exact-equality and unordered-or-equality style conditions across both single- and double-precision encodings.

## Important APIs/Data Structures
- `__m256`, `__m256d`, and `__m256i` are the core vector storage types.
- `__lasx_xvfcmp_ceq_s` and `__lasx_xvfcmp_ceq_d` cover ordered equality comparisons.
- `__lasx_xvfcmp_cueq_s` and `__lasx_xvfcmp_cueq_d` cover the unordered/equal variants.
- `ASSERTEQ_64` validates compare masks at 64-bit chunk granularity.
- Raw integer and unsigned-long writes encode precise bit-level operands, including zeros, all-ones patterns, and likely NaN/special cases.

## Control Flow
- `main()` is entirely fixture-driven and branch-free.
- The source starts with `ceq_s` cases, then expands into `cueq_s`, then double-precision `ceq_d`, and finally `cueq_d`.
- For each scenario, operands are written lane-by-lane, an expected mask vector is assembled, the compare intrinsic is invoked, and the result is checked with `ASSERTEQ_64`.
- The file ends by returning `0` if all assertions pass.

## Dependencies
- `../simd_correctness_check.h` for the equality assertion macro.
- `<lasxintrin.h>` for all LASX compare intrinsics and vector types.
- LoongArch LASX compile target and `-fno-strict-aliasing`.

## Integration Points
- Acts as one of the broader compare-condition regression files under GCC’s LoongArch LASX tests.
- Couples ordered and unordered equality conditions in one file, which helps catch condition-code lowering drift across related intrinsics.
- Because the file is large and mask-based, failures are likely reported at exact line numbers rather than through higher-level summaries.

## Risks
- The file name materially understates the actual scope: it is not just `ceq_s`, but also `cueq_s`, `ceq_d`, and `cueq_d`.
- Composite coverage makes the file efficient but reduces isolation; one source can fail for several distinct compare modes.
- The raw-bit fixture style is necessary for floating edge cases but obscures human-readable intent.
- The large size increases copy-paste risk and makes accidental intrinsic/file-name mismatch more likely.

## Test/Build Signals
- Build signal: compiled with `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: 54 assertion sites observed, with intrinsic counts of 8 `ceq_s`, 16 `cueq_s`, 15 `ceq_d`, and 12 `cueq_d`.
- Behavioral signal: expected outputs alternate between all-ones and zero masks, indicating explicit coverage of equality hits, misses, and unordered-sensitive cases.
- Completion signal: pass requires every `ASSERTEQ_64` check to succeed and `main` to return `0`.
