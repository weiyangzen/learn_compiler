# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/tbl_bf16.c

## Purpose
This file exercises SVE table lookup intrinsics, checking that GCC lowers the type-specific front ends to the common `tbl` instruction with the right element width and register ties. It is a DejaGNU `check-function-bodies` source that defines small wrappers whose bodies are expected to match the regex comments immediately above each wrapper.

## Important APIs/Data Structures
- Wrapper macros used here: `TEST_DUAL_Z`: Defines a wrapper with a data vector and an index/control vector, returning the first vector after applying the intrinsic.; `TEST_DUAL_Z_REV`: Defines the reversed dual-vector wrapper, using a temporary result to let the destination differ from argument order.
- ACLE entry points under test: `svtbl_bf16`, `svtbl`. These type-specific names are paired with overloaded spellings when `TEST_OVERLOADS` is enabled, so the same wrapper can validate both interfaces.
- Named wrappers checked by `check-function-bodies`: 3 functions, starting with `tbl_bf16_tied1` and ending with `tbl_bf16_untied`. Each comment block above a wrapper acts as the expected assembly contract.
- Expected assembly vocabulary in regex comments: `tbl`, `ret`. These mnemonics are the real data contract for the test, not the runtime value produced by the wrapper.

## Control Flow
Each wrapper has a straight-line body produced by the shared macro from `test_sve_acle.h`. The file contains 3 independent wrappers; there is no inter-function branching or shared mutable state. Reversed wrapper macros allocate a temporary result variable so destination/source aliasing can differ from the source-language operand order, which is central to the tied-versus-untied checks.

## Dependencies
- Shared harness dependency: `test_sve_acle.h` supplies the wrapper macro definitions, overload switch, and any optional streaming/ZA/ZT0 function attributes.
- DejaGNU directives in this file: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.

## Integration Points
- This source integrates with the AArch64 SVE DejaGNU assembly test pipeline through `check-function-bodies`, so its primary consumer is GCC testsuite automation rather than runtime code.
- It also integrates with the ACLE front end by pairing typed intrinsics such as `svtbl_bf16` with overloaded alternatives selected through `INVOKE`.
- Its type-specific front ends all converge on the same `tbl` instruction family, so the file is an integration point between ACLE type overloading and a shared backend expander.

## Risks
- Regex-driven asm tests are brittle: harmless instruction selection changes, different but equivalent `movprfx` placement, or register-choice differences can break the file even when semantics are unchanged.
- Because `tbl` is shared across many element types, a backend bug may manifest identically across multiple files, increasing duplication and making root-cause attribution rely on the element-width suffixes.

## Test/Build Signals
- Directives present: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Wrapper count: 3 regex-checked functions.
- Macro coverage: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`.
- Intrinsic surface: `svtbl_bf16`, `svtbl`.
- The decisive pass/fail signal is whether `check-function-bodies` can match each comment block against the compiler-emitted assembly for the corresponding wrapper.
