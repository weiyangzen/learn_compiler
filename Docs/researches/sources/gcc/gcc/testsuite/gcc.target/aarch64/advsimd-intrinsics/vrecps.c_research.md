# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vrecps.c

## Purpose
Exercises `vrecps*` and `vrecpsq*`, the reciprocal step estimate intrinsics used in reciprocal-refinement algorithms. The file is floating-point only and checks both ordinary inputs and special-value propagation behavior.

## Important APIs/data structures
- `expected` covers ordinary positive inputs; `expected_fp1`, `expected_fp2`, and `expected_fp3` cover NaN and infinity/zero combinations.
- `TEST_VRECPS` wraps the binary intrinsic calls and stores the raw floating-point bit patterns.
- Feature-gated FP16 vector declarations are enabled under `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC`.

## Control flow
1. `exec_vrecps` declares FP16 and FP32 vector inputs, second operands, and result vectors.
2. It initializes ordinary positive values for both operands and checks the resulting refinement-step values against `expected`.
3. It then runs three special-value phases: NaN inputs, mixed infinity/zero with normal values, and pure infinity/zero combinations, checking `expected_fp1`, `expected_fp2`, and `expected_fp3`.
4. `main` calls `exec_vrecps`.

## Dependencies
- `<arm_neon.h>`, `arm-neon-ref.h`, `compute-ref-data.h`, and `<math.h>`.
- FP16 coverage depends on `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC`.

## Integration points
- Complements `vrecpe.c`: `vrecpe` checks the initial reciprocal estimate, while `vrecps` checks the refinement-step intrinsic used with it.
- Uses `CHECK_FP` with raw hex encodings, making this a strict contract on emitted reciprocal-step semantics.

## Risks
- Exact estimate-step encodings are architecture-specific and can be brittle across implementation misunderstandings.
- Because this file mixes FP16 and FP32 under feature gating, a partial target configuration can reduce effective coverage.
- The special-case logic is representative but not exhaustive.

## Test/build signals
- No local `dg-*` directives are present.
- Passing requires exact bit-pattern matches for every enabled FP16 and FP32 variant in all four scenario groups.
