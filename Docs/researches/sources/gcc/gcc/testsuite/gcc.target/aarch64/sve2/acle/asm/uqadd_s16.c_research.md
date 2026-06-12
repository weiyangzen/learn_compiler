# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/uqadd_s16.c

## Purpose
Covers unsigned saturating add into signed elements under merging and zeroing predicates, including vector, scalar-register, and immediate operands over multiple boundary constants. In this specific file, the tested element/type variant is `uqadd_s16`.

## Important APIs/Data Structures
The main ACLE surface is `svuqadd_m`, `svuqadd_n_s16_m`, `svuqadd_n_s16_x`, `svuqadd_n_s16_z`, `svuqadd_s16_m`, `svuqadd_s16_x`, `svuqadd_s16_z`, `svuqadd_x`, and 1 more intrinsic spellings.
The source relies on `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `uqadd` regex.
Within this file, the helpers span tied operand layouts, untied destination cases, immediate operands, merging predicate forms, zeroing predicate forms. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation

## Integration Points
- The file contributes 39 codegen probes to the AArch64 GCC testsuite and focuses on the `uqadd` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- Register allocation is part of the contract: several tests accept or require extra `mov`/`movprfx` setup, so backend RA changes can break the regex even if semantics stay correct.
- The file documents unstable codegen expectations with `xfail`; removing those annotations prematurely would create noisy failures across compiler revisions.
- Immediate coverage is intentionally broad around signed and unsigned edge values; any change in constant materialization or saturation handling would surface here first.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `uqadd`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`, so one source file expands into multiple tiny codegen probes.
- It covers 39 explicit test instantiations and 9 distinct ACLE intrinsic spellings.
- Build gating: marks known register-allocation sensitive expectations as `xfail` instead of treating them as stable guarantees.
