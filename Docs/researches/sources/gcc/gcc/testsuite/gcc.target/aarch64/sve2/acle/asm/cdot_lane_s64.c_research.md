# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/cdot_lane_s64.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `cdot_lane_s64` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svcdot_lane_s64`
- Harness macros: `TEST_DUAL_Z` drives `cdot_lane_0_0_s64_tied1`; `TEST_DUAL_Z_REV` drives `cdot_lane_0_0_s64_tied2`; `TEST_DUAL_LANE_REG` drives `cdot_lane_z15_s64`
- Primary expected mnemonics: `cdot`
- Register-shaping patterns: `movprfx` for untied or retied destinations; scalar/immediate values materialized with `mov` into vector elements; callee-saved or high-numbered lane sources preserved with stack spill/reload shims

## Control Flow
- The file declares 18 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG`.
- Representative control-flow expectations: `cdot_lane_0_0_s64_tied1` expects `cdot`; `cdot_lane_0_0_s64_tied2` expects `cdot`; `cdot_lane_0_0_s64_tied3` expects `cdot`; `cdot_lane_0_0_s64_untied` expects `cdot`; ...

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.
- Lane-register coverage is wired into the harness through `TEST_DUAL_LANE_REG`, which exercises architectural constraints around z8/z15/z16 style lane sources that may require moves or spills before the target instruction can be issued.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.
- Lane-index cases are sensitive to architectural encoding limits; regressions can appear as wrong lane numbers, rejected high-numbered lane registers, or unnecessary spill code.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Case coverage signal: 18 named wrapper(s) probe operand aliasing and encoding variants such as `cdot_lane_0_0_s64_tied1`, `cdot_lane_0_0_s64_tied2`, `cdot_lane_0_0_s64_tied3`, `cdot_lane_0_0_s64_untied`, `cdot_lane_0_90_s64_tied1`, ....
