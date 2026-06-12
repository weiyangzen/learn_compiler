# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/binary_op_float.inc

## Purpose
Acts as a reusable AdvSIMD test template that concrete translation units include after defining test-specific macros, expected data, or intrinsic family names.

## Important APIs/Data Structures
Important macro APIs: `FNNAME1`, `FNNAME`, `TEST_BINARY_OP1`, `TEST_BINARY_OP`, `FLOAT16_VARIANT`, `FLOAT_VARIANT`, `TEST_MACRO_NO64BIT_VARIANT_1_5`. Helper routines defined directly here include `main(void)`.

## Control Flow
When included by a concrete test, control flow is typically `main -> exec_* helper -> vector setup/load -> intrinsic invocation -> result check`, with macros expanding the repetitive per-type/per-lane cases.

## Dependencies
Direct headers: `math.h`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
Integration is include-driven: many neighboring test files consume this file, so its naming conventions and helper semantics become part of the local harness contract. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
No explicit DejaGnu directives appear in the file body; behavior is inherited from the including or consuming test context. Successful coverage here requires runtime execution in addition to successful compilation, usually on an AArch64 target, emulator, or simulator configured with the requested extensions.
