# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/subr_f64_notrap.c

## Purpose
This file exercises reverse subtraction intrinsics, emphasizing operand-order-sensitive code generation and the compiler’s use of `fsubr` or `subr`-equivalent patterns instead of plain subtraction. It is a DejaGNU `check-function-bodies` source that defines small wrappers whose bodies are expected to match the regex comments immediately above each wrapper. The `-fno-trapping-math` directive makes the file a non-trapping variant, so it specifically documents the code-generation behavior GCC is allowed to use when FP exceptions need not be preserved.

## Important APIs/Data Structures
- Wrapper macros used here: `TEST_UNIFORM_Z`: Defines one wrapper that returns a vector result after executing one intrinsic expression. The wrapper receives four candidate vector operands and two predicates and normally returns z0.; `TEST_UNIFORM_ZD`: Defines one wrapper that returns a vector result while also accepting a scalar d4-style argument used for scalar-immediate or scalar-lane forms.
- ACLE entry points under test: `svsubr_f64_m`, `svsubr_m`, `svsubr_n_f64_m`, `svsubr_f64_z`, `svsubr_z`, `svsubr_n_f64_z`, `svsubr_f64_x`, `svsubr_x`, `svsubr_n_f64_x`, `svptrue_b64`. These type-specific names are paired with overloaded spellings when `TEST_OVERLOADS` is enabled, so the same wrapper can validate both interfaces.
- Named wrappers checked by `check-function-bodies`: 42 functions, starting with `subr_f64_m_tied1` and ending with `ptrue_subr_m1_f64_x_untied`. Each comment block above a wrapper acts as the expected assembly contract.
- Expected assembly vocabulary in regex comments: `fsubr`, `fsub`, `movprfx`, `fmov`, `mov`, `ret`. These mnemonics are the real data contract for the test, not the runtime value produced by the wrapper.

## Control Flow
Each wrapper has a straight-line body produced by the shared macro from `test_sve_acle.h`. The file contains 42 independent wrappers; there is no inter-function branching or shared mutable state. The wrapper evaluates one intrinsic call, stores the result into `z0`, `p0`, or a temporary, and returns immediately. In the `ptrue_*` cases, the predicate operand is synthesized inline with `svptrue_*()`, making the control flow depend on full-lane predication rather than an incoming predicate parameter.

## Dependencies
- Shared harness dependency: `test_sve_acle.h` supplies the wrapper macro definitions, overload switch, and any optional streaming/ZA/ZT0 function attributes.
- DejaGNU directives in this file: `dg-additional-options "-fno-trapping-math"`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.

## Integration Points
- This source integrates with the AArch64 SVE DejaGNU assembly test pipeline through `check-function-bodies`, so its primary consumer is GCC testsuite automation rather than runtime code.
- It also integrates with the ACLE front end by pairing typed intrinsics such as `svsubr_f64_m` with overloaded alternatives selected through `INVOKE`.
- The tied/untied cases integrate directly with register-allocation and `movprfx` formation logic, making the test sensitive to how GCC preserves destructive destination semantics under predication.

## Risks
- Regex-driven asm tests are brittle: harmless instruction selection changes, different but equivalent `movprfx` placement, or register-choice differences can break the file even when semantics are unchanged.
- These subtraction tests are especially sensitive to operand order and immediate canonicalization; backend rewrites from subtraction to addition of a negated constant, or from `fsub` to `fsubr`, can be either the intended behavior or an unexpected regression depending on the specific case.
- The non-trapping variants intentionally rely on relaxed FP-exception semantics, so copying their expectations into trapping contexts would overfit the optimizer and could mask real IEEE-exception handling regressions.

## Test/Build Signals
- Directives present: `dg-additional-options "-fno-trapping-math"`, `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`.
- Wrapper count: 42 regex-checked functions.
- Macro coverage: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`.
- Intrinsic surface: `svsubr_f64_m`, `svsubr_m`, `svsubr_n_f64_m`, `svsubr_f64_z`, `svsubr_z`, `svsubr_n_f64_z`, `svsubr_f64_x`, `svsubr_x`, ....
- The decisive pass/fail signal is whether `check-function-bodies` can match each comment block against the compiler-emitted assembly for the corresponding wrapper.
