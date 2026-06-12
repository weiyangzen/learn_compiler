# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/cdot_s32.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `cdot_s32` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svcdot_s32`
- Harness macros: `TEST_DUAL_Z` drives `cdot_0_s32_tied1`; `TEST_DUAL_Z_REV` drives `cdot_0_s32_tied2`
- Primary expected mnemonics: `cdot`
- Register-shaping patterns: `movprfx` for untied or retied destinations; scalar/immediate values materialized with `mov` into vector elements

## Control Flow
- The file declares 16 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`.
- Representative control-flow expectations: `cdot_0_s32_tied1` expects `cdot`; `cdot_0_s32_tied2` expects `cdot`; `cdot_0_s32_tied3` expects `cdot`; `cdot_0_s32_untied` expects `cdot`; ...

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Case coverage signal: 16 named wrapper(s) probe operand aliasing and encoding variants such as `cdot_0_s32_tied1`, `cdot_0_s32_tied2`, `cdot_0_s32_tied3`, `cdot_0_s32_untied`, `cdot_90_s32_tied1`, ....
