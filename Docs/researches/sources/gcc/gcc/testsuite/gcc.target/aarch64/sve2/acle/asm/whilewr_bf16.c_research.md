# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/whilewr_bf16.c

## Purpose
Checks pointer-range write predicates and ensures the element type drives the predicate lane size while addresses remain 64-bit pointer operands. In this specific file, the tested element/type variant is `whilewr_bf16`.

## Important APIs/Data Structures
The main ACLE surface is `svwhilewr`, `svwhilewr_bf16`.
The source relies on `TEST_COMPARE_S` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `whilewr` regex.
Within this file, the helpers span pointer range endpoints. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation

## Integration Points
- The file contributes 5 codegen probes to the AArch64 GCC testsuite and focuses on the `whilewr` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_COMPARE_S`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- Register allocation is part of the contract: several tests accept or require extra `mov`/`movprfx` setup, so backend RA changes can break the regex even if semantics stay correct.
- The compare mnemonic itself is semantically important: signed forms use `whilege`/`whilegt` or `whilele`/`whilelt`, while unsigned forms switch to `whilehs` or `whilels` in the checked regex.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `whilewr`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_COMPARE_S`, so one source file expands into multiple tiny codegen probes.
- It covers 5 explicit test instantiations and 2 distinct ACLE intrinsic spellings.
- Build gating: guards final assembly matching away from `ilp32`, because these pointer tests assume 64-bit address registers.
