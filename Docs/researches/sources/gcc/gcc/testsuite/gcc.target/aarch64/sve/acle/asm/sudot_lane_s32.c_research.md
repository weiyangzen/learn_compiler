# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sudot_lane_s32.c

## Purpose
This file exercises signed-by-unsigned dot-product lane forms, including explicit lane indices and constrained source registers. It is a DejaGNU `check-function-bodies` source that defines small wrappers whose bodies are expected to match the regex comments immediately above each wrapper. The file is also a target-gated test: it only makes sense when the backend advertises the I8MM instruction subset and the added `-march` string enables that encoding space.

## Important APIs/Data Structures
- Wrapper macros used here: `TEST_TRIPLE_Z`: Defines a vector-returning wrapper with three logical data operands split across two vector element types plus predicate placeholders.; `TEST_TRIPLE_Z_REV2`: Defines the second reversed-operand triple-vector wrapper variant for destination/source tie testing.; `TEST_TRIPLE_Z_REV`: Defines a reversed-operand triple-vector wrapper that materializes a temporary result variable so the expected destination register pattern can differ from source ordering.; `TEST_TRIPLE_LANE_REG`: Defines a wrapper around fixed architectural registers so the test can prove lane forms also work when the lane source lives in a constrained register like z8 or z16.
- ACLE entry points under test: `svsudot_lane_s32`, `svsudot_lane`. These type-specific names are paired with overloaded spellings when `TEST_OVERLOADS` is enabled, so the same wrapper can validate both interfaces.
- Named wrappers checked by `check-function-bodies`: 9 functions, starting with `sudot_lane_0_s32_tied1` and ending with `sudot_lane_z16_s32`. Each comment block above a wrapper acts as the expected assembly contract.
- Expected assembly vocabulary in regex comments: `movprfx`, `sudot`, `mov`, `str`, `ldr`, `ret`. These mnemonics are the real data contract for the test, not the runtime value produced by the wrapper.

## Control Flow
Each wrapper has a straight-line body produced by the shared macro from `test_sve_acle.h`. The file contains 9 independent wrappers; there is no inter-function branching or shared mutable state. The lane-register case first binds fixed registers via local `register ... __asm(...)` declarations, passes them through empty asm statements, invokes the intrinsic, and then emits another empty asm use so the destination stays live for the final pattern match.

## Dependencies
- Shared harness dependency: `test_sve_acle.h` supplies the wrapper macro definitions, overload switch, and any optional streaming/ZA/ZT0 function attributes.
- DejaGNU directives in this file: `dg-require-effective-target aarch64_asm_i8mm_ok`, `dg-additional-options "-march=armv8.2-a+sve+i8mm"`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Backend feature dependency: the target must satisfy `aarch64_asm_i8mm_ok`, and the test additionally requests `-march=armv8.2-a+sve+i8mm`.

## Integration Points
- This source integrates with the AArch64 SVE DejaGNU assembly test pipeline through `check-function-bodies`, so its primary consumer is GCC testsuite automation rather than runtime code.
- It also integrates with the ACLE front end by pairing typed intrinsics such as `svsudot_lane_s32` with overloaded alternatives selected through `INVOKE`.
- It is also an integration point with the i8mm-enabled backend patterns that recognize mixed signed/unsigned dot products and lane/scalar broadcasts.

## Risks
- Regex-driven asm tests are brittle: harmless instruction selection changes, different but equivalent `movprfx` placement, or register-choice differences can break the file even when semantics are unchanged.
- The dot-product files depend on optional architectural support; failures can indicate target-setup drift just as easily as a lowering bug.

## Test/Build Signals
- Directives present: `dg-require-effective-target aarch64_asm_i8mm_ok`, `dg-additional-options "-march=armv8.2-a+sve+i8mm"`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Wrapper count: 9 regex-checked functions.
- Macro coverage: `TEST_TRIPLE_Z`, `TEST_TRIPLE_Z_REV2`, `TEST_TRIPLE_Z_REV`, `TEST_TRIPLE_LANE_REG`.
- Intrinsic surface: `svsudot_lane_s32`, `svsudot_lane`.
- The decisive pass/fail signal is whether `check-function-bodies` can match each comment block against the compiler-emitted assembly for the corresponding wrapper.
