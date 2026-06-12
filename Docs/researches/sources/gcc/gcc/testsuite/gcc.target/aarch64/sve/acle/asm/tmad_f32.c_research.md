# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/tmad_f32.c

## Purpose
This file exercises `svtmad*` tensor multiply-add style intrinsics with immediate lane selectors 0 through 7, ensuring the selector is encoded directly in `ftmad`. It is a DejaGNU `check-function-bodies` source that defines small wrappers whose bodies are expected to match the regex comments immediately above each wrapper. The top-level skip directive prevents running the test under `-DSTREAMING_COMPATIBLE`, so the reportable purpose includes protecting an instruction sequence that is not expected in that mode.

## Important APIs/Data Structures
- Wrapper macros used here: `TEST_UNIFORM_Z`: Defines one wrapper that returns a vector result after executing one intrinsic expression. The wrapper receives four candidate vector operands and two predicates and normally returns z0.
- ACLE entry points under test: `svtmad_f32`, `svtmad`. These type-specific names are paired with overloaded spellings when `TEST_OVERLOADS` is enabled, so the same wrapper can validate both interfaces.
- Named wrappers checked by `check-function-bodies`: 10 functions, starting with `tmad_0_f32_tied1` and ending with `tmad_7_f32`. Each comment block above a wrapper acts as the expected assembly contract.
- Expected assembly vocabulary in regex comments: `movprfx`, `ftmad`, `mov`, `ret`. These mnemonics are the real data contract for the test, not the runtime value produced by the wrapper.

## Control Flow
Each wrapper has a straight-line body produced by the shared macro from `test_sve_acle.h`. The file contains 10 independent wrappers; there is no inter-function branching or shared mutable state. The wrapper evaluates one intrinsic call, stores the result into `z0`, `p0`, or a temporary, and returns immediately.

## Dependencies
- Shared harness dependency: `test_sve_acle.h` supplies the wrapper macro definitions, overload switch, and any optional streaming/ZA/ZT0 function attributes.
- DejaGNU directives in this file: `dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" }`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Test-mode dependency: the file explicitly opts out of `-DSTREAMING_COMPATIBLE`, indicating that the expected instruction sequence is mode-sensitive.

## Integration Points
- This source integrates with the AArch64 SVE DejaGNU assembly test pipeline through `check-function-bodies`, so its primary consumer is GCC testsuite automation rather than runtime code.
- It also integrates with the ACLE front end by pairing typed intrinsics such as `svtmad_f32` with overloaded alternatives selected through `INVOKE`.
- The immediate-selector cases integrate with constant-folding and instruction-encoding validation, because the backend must keep the selector as a literal `#imm` in the final `ftmad`.

## Risks
- Regex-driven asm tests are brittle: harmless instruction selection changes, different but equivalent `movprfx` placement, or register-choice differences can break the file even when semantics are unchanged.
- Immediate coverage is explicit but finite: the file proves selectors 0-7 only for the tested element width, and any future encoding extension would require new wrappers.

## Test/Build Signals
- Directives present: `dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" }`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Wrapper count: 10 regex-checked functions.
- Macro coverage: `TEST_UNIFORM_Z`.
- Intrinsic surface: `svtmad_f32`, `svtmad`.
- The decisive pass/fail signal is whether `check-function-bodies` can match each comment block against the compiler-emitted assembly for the corresponding wrapper.
