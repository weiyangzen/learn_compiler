# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/whilegt_c16.c

## Purpose
Exercises predicate-generating `whilegt` comparisons across signed, unsigned, tuple-predicate, or counted-predicate forms and matches the exact compare opcode that GCC selects. In this specific file, the tested element/type variant is `whilegt_c16`.

## Important APIs/Data Structures
The main ACLE surface is `svwhilegt_c16`, `svwhilegt_c16_s64`, `svwhilegt_c16_u64`.
The source relies on `TEST_COMPARE_S_C` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `whilegt` regex.
Within this file, the helpers span immediate operands, counted predicate results. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation
- SVE2.1-enabled front-end and assembler support because the file opts into `+sve2p1`
- Optional `+sme2` streaming support when `STREAMING_COMPATIBLE` is defined

## Integration Points
- The file contributes 12 codegen probes to the AArch64 GCC testsuite and focuses on the `whilegt` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_COMPARE_S_C`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- Register allocation is part of the contract: several tests accept or require extra `mov`/`movprfx` setup, so backend RA changes can break the regex even if semantics stay correct.
- This coverage depends on SVE2.1 availability and can silently downgrade from assembler validation to compile-only validation on older toolchains.
- The compare mnemonic itself is semantically important: signed forms use `whilege`/`whilegt` or `whilele`/`whilelt`, while unsigned forms switch to `whilehs` or `whilels` in the checked regex.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `whilegt`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_COMPARE_S_C`, so one source file expands into multiple tiny codegen probes.
- It covers 12 explicit test instantiations and 3 distinct ACLE intrinsic spellings.
- Directive-level build coverage distinguishes assembler-capable targets from fallback compile-only targets.
- Build gating: assembles directly only when the target advertises `aarch64_asm_sve2p1_ok`; otherwise it falls back to compile-only coverage.
- Build gating: enables `+sve2p1` explicitly inside the test translation unit.
- Build gating: adds `+sme2` under `STREAMING_COMPATIBLE` to keep tuple/count predicates available in streaming mode.
