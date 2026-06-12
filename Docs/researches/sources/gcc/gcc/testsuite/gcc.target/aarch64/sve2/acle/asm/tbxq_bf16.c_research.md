# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/tbxq_bf16.c

## Purpose
Validates SVE2.1 quarter-table-extend intrinsics, including intentionally weak RA cases and the fallback move patterns around `tbx`. In this specific file, the tested element/type variant is `tbxq_bf16`.

## Important APIs/Data Structures
The main ACLE surface is `svtbx`, `svtbx_bf16`.
The source relies on `TEST_DUAL_Z`, `TEST_DUAL_Z_REV` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `tbx` regex.
Within this file, the helpers span tied operand layouts, untied destination cases. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation
- SVE2.1-enabled front-end and assembler support because the file opts into `+sve2p1`

## Integration Points
- The file contributes 4 codegen probes to the AArch64 GCC testsuite and focuses on the `tbx` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- Register allocation is part of the contract: several tests accept or require extra `mov`/`movprfx` setup, so backend RA changes can break the regex even if semantics stay correct.
- This coverage depends on SVE2.1 availability and can silently downgrade from assembler validation to compile-only validation on older toolchains.
- These tests are sensitive to register tuple formatting and destination aliasing, so harmless pretty-printing or operand-order shifts in the assembler output can invalidate the expected pattern.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `tbx`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, so one source file expands into multiple tiny codegen probes.
- It covers 4 explicit test instantiations and 2 distinct ACLE intrinsic spellings.
- Directive-level build coverage distinguishes assembler-capable targets from fallback compile-only targets.
- Build gating: assembles directly only when the target advertises `aarch64_asm_sve2p1_ok`; otherwise it falls back to compile-only coverage.
- Build gating: skips streaming-compatible assembly where the instruction is not valid in that mode.
- Build gating: enables `+sve2p1` explicitly inside the test translation unit.
