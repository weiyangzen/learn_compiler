# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vpminmaxnm_f16_1.c

## Purpose
- This file is a hand-written FP16 runtime test for pairwise no-NaN min/max intrinsics. It checks both pairwise reduction shape and the special NaN/Inf handling promised by the `nm` variants.
- It covers both 64-bit and 128-bit vector forms and both min and max directions in one source.

## Important APIs/Data Structures
- Observed intrinsic entry points: `vpminnm_f16`, `vpminnmq_f16`, `vpmaxnm_f16`, `vpmaxnmq_f16`.
- Separate expected tables distinguish min and max behavior: `expected_min_static`, `expected_max`, `expected_max_static`.
- Input vectors mix ordinary numbers, NaNs, `+Inf`, and `-Inf`, which makes the test more semantic than the template-driven nominal-path wrappers.

## Control Flow
- The test loads explicit FP16 source arrays, executes `vpminnm*` and `vpmaxnm*` for both narrow and wide vectors, stores results, and checks them with `CHECK_FP` after each phase.
- The same loaded source vectors are reused across min and max phases, which isolates semantic differences to the intrinsic under test rather than to setup code.

## Dependencies
- Direct includes: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`.
- Target gating and options: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */` `/* { dg-add-options arm_v8_2a_fp16_neon } */` `/* { dg-skip-if "" { arm*-*-* } } */`
- Uses the common AdvSIMD reference macros from `arm-neon-ref.h` and `compute-ref-data.h` for loading/storing/checking FP16 vectors.

## Integration Points
- Directly exercises GCC exposure of the Armv8.2-A FP16 pairwise min/max-no-NaN operations.
- This file bridges semantic coverage that would be awkward to encode in the generic `vpXXX*.inc` templates, because NaN-min/max rules need custom expected tables.

## Risks
- The file is manually enumerated and therefore high-maintenance if the intrinsic API surface or lane coverage strategy changes.
- Only the listed special values are tested; alternative NaN payloads or denormals are outside scope.
- Because expected answers are literal hex encodings, review mistakes are possible.

## Test/Build Signals
- Runtime validation uses repeated `CHECK_FP` calls after each intrinsic form.
- The file has an explicit `main` entry point and target gating for FP16 NEON execution.
- DejaGnu directives present: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */` `/* { dg-add-options arm_v8_2a_fp16_neon } */` `/* { dg-skip-if "" { arm*-*-* } } */`
