# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/subwt_u16.c

## Purpose
Verifies that the widening unsigned subtract-top ACLE entry points lower to a single `usubwt` instruction across tied, untied, scalar-register, and immediate forms. In this specific file, the tested element/type variant is `subwt_u16`.

## Important APIs/Data Structures
The main ACLE surface is `svsubwt`, `svsubwt_n_u16`, `svsubwt_u16`.
The source relies on `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `subwt` regex.
Within this file, the helpers span tied operand layouts, untied destination cases, immediate operands. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation

## Integration Points
- The file contributes 7 codegen probes to the AArch64 GCC testsuite and focuses on the `subwt` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- Register allocation is part of the contract: several tests accept or require extra `mov`/`movprfx` setup, so backend RA changes can break the regex even if semantics stay correct.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `subwt`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`, so one source file expands into multiple tiny codegen probes.
- It covers 7 explicit test instantiations and 3 distinct ACLE intrinsic spellings.
