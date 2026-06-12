# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/xar_s16.c

## Purpose
Validates the exclusive-OR-and-rotate immediate intrinsics, including canonical `xar` lowering for small rotates and the optimized `eor` form for full element-width rotates. In this specific file, the tested element/type variant is `xar_s16`.

## Important APIs/Data Structures
The main ACLE surface is `svxar`, `svxar_n_s16`.
The source relies on `TEST_UNIFORM_Z` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `xar` regex.
Within this file, the helpers span tied operand layouts, untied destination cases, immediate operands. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation

## Integration Points
- The file contributes 9 codegen probes to the AArch64 GCC testsuite and focuses on the `xar` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_UNIFORM_Z`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- Register allocation is part of the contract: several tests accept or require extra `mov`/`movprfx` setup, so backend RA changes can break the regex even if semantics stay correct.
- The rotate amount is part of the opcode contract, and the largest immediate intentionally canonicalizes to `eor`; missed combines would show up as extra instructions or the wrong mnemonic.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `xar`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_UNIFORM_Z`, so one source file expands into multiple tiny codegen probes.
- It covers 9 explicit test instantiations and 2 distinct ACLE intrinsic spellings.
