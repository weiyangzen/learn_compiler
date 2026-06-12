# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vrecpe.c

## Purpose
Tests `vrecpe*` and `vrecpeq*`, the reciprocal estimate intrinsics, over unsigned integer and floating-point vector forms. The floating-point path is the main focus and includes ordinary positive/negative values plus several special-value cases such as NaN, infinity, zero, negative zero, and very large negative magnitudes.

## Important APIs/data structures
- Scenario tables are split into `expected_positive`, `expected_negative`, `expected_fp1`, `expected_fp2`, `expected_fp3`, and `expected_fp4`.
- `TEST_VRECPE` is the central macro that calls `vrecpe_*`/`vrecpeq_*` and stores the raw bit patterns for comparison.
- Conditional `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC` blocks add FP16 vector coverage when the target supports it.

## Control flow
1. `exec_vrecpe` declares integer and floating-point vector inputs and results, with FP16 variants under feature gating.
2. It first checks positive ordinary values, then negative ordinary values, comparing against `expected_positive` and `expected_negative`.
3. It drives floating-point special cases in stages: `(NaN, infinity)`, `(zero, large value)`, `(-0, -infinity)`, and a very large negative value, checking each stage against the corresponding expected table.
4. `main` calls `exec_vrecpe`.

## Dependencies
- `<arm_neon.h>`, `arm-neon-ref.h`, `compute-ref-data.h`, and `<math.h>`.
- FP16 branches depend on `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC`.

## Integration points
- Exercises both integer and floating reciprocal-estimate intrinsic overload sets in one file.
- The raw-hex `CHECK_FP` comparisons make this a backend-level contract for exact estimate encodings, not merely approximate numerical behavior.

## Risks
- Reciprocal estimate instructions are approximation-producing by definition, so the file is tightly bound to the architecture’s exact specified estimate encoding.
- Conditional FP16 sections mean target-feature differences can change coverage substantially.
- Using raw floating-point bit patterns makes host/toolchain formatting bugs more visible but also more brittle.

## Test/build signals
- No file-local `dg-*` directives are present.
- Successful runs require exact integer `CHECK` matches and exact floating-point `CHECK_FP` bit-pattern matches for all enabled feature branches.
