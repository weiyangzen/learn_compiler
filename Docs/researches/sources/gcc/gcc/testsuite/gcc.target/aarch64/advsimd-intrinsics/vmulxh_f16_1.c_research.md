# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmulxh_f16_1.c

## Purpose
- This file is a table-driven scalar FP16 binary test wrapper. It binds one scalar AdvSIMD/FP16 intrinsic to a shared template and supplies exact 16-bit expected encodings.
- The emphasis is on bit-exact scalar behavior under FP16 hardware support, including special values where the expected array encodes the required representation explicitly.

## Important APIs/Data Structures
- Key configuration macros: `TEST_MSG`, `INSN_NAME`, `INPUT_1`, `INPUT_2`, `EXPECTED`, `INPUT_TYPE`, `OUTPUT_TYPE`, `OUTPUT_TYPE`.
- Expected data tables: `expected`.
- Shared execution template: `binary_scalar_op.inc`.

## Control Flow
- File-local logic is declarative: define inputs and expected encodings, then include the shared scalar template.
- The included template is responsible for iterating over the sample inputs, executing the configured intrinsic, and comparing raw FP16 output encodings against the supplied tables.
- This wrapper therefore acts as metadata plus oracle data rather than as a hand-written test loop.

## Dependencies
- Direct headers observed: `arm_fp16.h`, `binary_scalar_op.inc`.
- Target gating and options come from DejaGnu directives in the file body: `/* { dg-require-effective-target arm_v8_2a_fp16_scalar_hw } */` `/* { dg-add-options arm_v8_2a_fp16_scalar }  */` `/* { dg-skip-if "" { arm*-*-* } } */`
- The actual loop body lives in `binary_scalar_op.inc`, which is included but not part of the listed subset for this work item.

## Integration Points
- Integrates scalar FP16 builtin declarations with the shared testsuite template mechanism used across the AdvSIMD directory.
- The file-level macros are the contract between this wrapper and the template; changing names or expected array shapes would break that contract.

## Risks
- Bit-pattern oracles are precise but fragile: any mistake in an expected hex literal invalidates the test even when the intrinsic implementation is correct.
- Because the control flow is hidden in a non-listed template, maintainers have to reason across two files to change coverage.
- Hardware gating means the test only runs where FP16 scalar support is available.

## Test/Build Signals
- Runtime validation is driven through the included scalar template rather than an explicit local `main`.
- DejaGnu directives in the wrapper enforce FP16 target availability and options: `/* { dg-require-effective-target arm_v8_2a_fp16_scalar_hw } */` `/* { dg-add-options arm_v8_2a_fp16_scalar }  */` `/* { dg-skip-if "" { arm*-*-* } } */`
