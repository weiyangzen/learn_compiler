# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sudot_s32.c

## Purpose
This file exercises signed-by-unsigned dot-product vector and scalar-broadcast forms, checking both full-vector and `_n_` scalar expansion variants. It is a DejaGNU `check-function-bodies` source that defines small wrappers whose bodies are expected to match the regex comments immediately above each wrapper. The file is also a target-gated test: it only makes sense when the backend advertises the I8MM instruction subset and the added `-march` string enables that encoding space.

## Important APIs/Data Structures
- Wrapper macros used here: `TEST_TRIPLE_Z`: Defines a vector-returning wrapper with three logical data operands split across two vector element types plus predicate placeholders.; `TEST_TRIPLE_Z_REV`: Defines a reversed-operand triple-vector wrapper that materializes a temporary result variable so the expected destination register pattern can differ from source ordering.; `TEST_TRIPLE_ZX`: Defines a vector-returning wrapper that mixes vector operands with a scalar element argument.
- ACLE entry points under test: `svsudot_s32`, `svsudot`, `svsudot_n_s32`. These type-specific names are paired with overloaded spellings when `TEST_OVERLOADS` is enabled, so the same wrapper can validate both interfaces.
- Named wrappers checked by `check-function-bodies`: 4 functions, starting with `sudot_s32_tied1` and ending with `sudot_9_s32_tied`. Each comment block above a wrapper acts as the expected assembly contract.
- Expected assembly vocabulary in regex comments: `movprfx`, `usdot`, `mov`, `ret`. These mnemonics are the real data contract for the test, not the runtime value produced by the wrapper.

## Control Flow
Each wrapper has a straight-line body produced by the shared macro from `test_sve_acle.h`. The file contains 4 independent wrappers; there is no inter-function branching or shared mutable state. Reversed wrapper macros allocate a temporary result variable so destination/source aliasing can differ from the source-language operand order, which is central to the tied-versus-untied checks.

## Dependencies
- Shared harness dependency: `test_sve_acle.h` supplies the wrapper macro definitions, overload switch, and any optional streaming/ZA/ZT0 function attributes.
- DejaGNU directives in this file: `dg-require-effective-target aarch64_asm_i8mm_ok`, `dg-additional-options "-march=armv8.2-a+sve+i8mm"`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Backend feature dependency: the target must satisfy `aarch64_asm_i8mm_ok`, and the test additionally requests `-march=armv8.2-a+sve+i8mm`.

## Integration Points
- This source integrates with the AArch64 SVE DejaGNU assembly test pipeline through `check-function-bodies`, so its primary consumer is GCC testsuite automation rather than runtime code.
- It also integrates with the ACLE front end by pairing typed intrinsics such as `svsudot_s32` with overloaded alternatives selected through `INVOKE`.
- It is also an integration point with the i8mm-enabled backend patterns that recognize mixed signed/unsigned dot products and lane/scalar broadcasts.

## Risks
- Regex-driven asm tests are brittle: harmless instruction selection changes, different but equivalent `movprfx` placement, or register-choice differences can break the file even when semantics are unchanged.
- The dot-product files depend on optional architectural support; failures can indicate target-setup drift just as easily as a lowering bug.

## Test/Build Signals
- Directives present: `dg-require-effective-target aarch64_asm_i8mm_ok`, `dg-additional-options "-march=armv8.2-a+sve+i8mm"`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Wrapper count: 4 regex-checked functions.
- Macro coverage: `TEST_TRIPLE_Z`, `TEST_TRIPLE_Z_REV`, `TEST_TRIPLE_ZX`.
- Intrinsic surface: `svsudot_s32`, `svsudot`, `svsudot_n_s32`.
- The decisive pass/fail signal is whether `check-function-bodies` can match each comment block against the compiler-emitted assembly for the corresponding wrapper.
