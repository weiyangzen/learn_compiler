# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sub_u16.c

## Purpose
This file exercises forward subtraction intrinsics, checking plain vector-vector forms plus scalar/immediate variants and the `m`, `z`, and `x` predication modes where present. It is a DejaGNU `check-function-bodies` source that defines small wrappers whose bodies are expected to match the regex comments immediately above each wrapper.

## Important APIs/Data Structures
- Wrapper macros used here: `TEST_UNIFORM_Z`: Defines one wrapper that returns a vector result after executing one intrinsic expression. The wrapper receives four candidate vector operands and two predicates and normally returns z0.; `TEST_UNIFORM_ZX`: wrapper macro used to build one or more test functions
- ACLE entry points under test: `svsub_u16_m`, `svsub_m`, `svsub_n_u16_m`, `svsub_u16_z`, `svsub_z`, `svsub_n_u16_z`, `svsub_u16_x`, `svsub_x`, `svsub_n_u16_x`. These type-specific names are paired with overloaded spellings when `TEST_OVERLOADS` is enabled, so the same wrapper can validate both interfaces.
- Named wrappers checked by `check-function-bodies`: 37 functions, starting with `sub_u16_m_tied1` and ending with `sub_m32768_u16_x`. Each comment block above a wrapper acts as the expected assembly contract.
- Expected assembly vocabulary in regex comments: `subr`, `sub`, `movprfx`, `mov`, `ret`. These mnemonics are the real data contract for the test, not the runtime value produced by the wrapper.

## Control Flow
Each wrapper has a straight-line body produced by the shared macro from `test_sve_acle.h`. The file contains 37 independent wrappers; there is no inter-function branching or shared mutable state. The wrapper evaluates one intrinsic call, stores the result into `z0`, `p0`, or a temporary, and returns immediately.

## Dependencies
- Shared harness dependency: `test_sve_acle.h` supplies the wrapper macro definitions, overload switch, and any optional streaming/ZA/ZT0 function attributes.
- DejaGNU directives in this file: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.

## Integration Points
- This source integrates with the AArch64 SVE DejaGNU assembly test pipeline through `check-function-bodies`, so its primary consumer is GCC testsuite automation rather than runtime code.
- It also integrates with the ACLE front end by pairing typed intrinsics such as `svsub_u16_m` with overloaded alternatives selected through `INVOKE`.
- The tied/untied cases integrate directly with register-allocation and `movprfx` formation logic, making the test sensitive to how GCC preserves destructive destination semantics under predication.

## Risks
- Regex-driven asm tests are brittle: harmless instruction selection changes, different but equivalent `movprfx` placement, or register-choice differences can break the file even when semantics are unchanged.
- These subtraction tests are especially sensitive to operand order and immediate canonicalization; backend rewrites from subtraction to addition of a negated constant, or from `fsub` to `fsubr`, can be either the intended behavior or an unexpected regression depending on the specific case.

## Test/Build Signals
- Directives present: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Wrapper count: 37 regex-checked functions.
- Macro coverage: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- Intrinsic surface: `svsub_u16_m`, `svsub_m`, `svsub_n_u16_m`, `svsub_u16_z`, `svsub_z`, `svsub_n_u16_z`, `svsub_u16_x`, `svsub_x`, ....
- The decisive pass/fail signal is whether `check-function-bodies` can match each comment block against the compiler-emitted assembly for the corresponding wrapper.
