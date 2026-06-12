# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/bfmlslt_lane_f32.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `bfmlslt_lane_f32` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svbfmlslt_lane_f32`
- Harness macros: `TEST_DUAL_Z` drives `bfmlslt_lane_0_f32_tied1`; `TEST_DUAL_Z_REV` drives `bfmlslt_lane_0_f32_tied2`; `TEST_DUAL_LANE_REG` drives `bfmlslt_lane_z8_f32`
- Primary expected mnemonics: `bfmlslt`
- Register-shaping patterns: `movprfx` for untied or retied destinations; scalar/immediate values materialized with `mov` into vector elements; callee-saved or high-numbered lane sources preserved with stack spill/reload shims

## Control Flow
- The file declares 8 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG`.
- Representative control-flow expectations: `bfmlslt_lane_0_f32_tied1` expects `bfmlslt`; `bfmlslt_lane_0_f32_tied2` expects `bfmlslt`; `bfmlslt_lane_0_f32_tied3` expects `bfmlslt`; `bfmlslt_lane_0_f32_untied` expects `bfmlslt`; ...

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: uses target pragma `"+sve2p1"`; uses target pragma `"+sme2"`; distinguishes assembler-capable SVE2.1 environments from compile-only fallback environments; includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.
- Lane-register coverage is wired into the harness through `TEST_DUAL_LANE_REG`, which exercises architectural constraints around z8/z15/z16 style lane sources that may require moves or spills before the target instruction can be issued.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.
- Lane-index cases are sensitive to architectural encoding limits; regressions can appear as wrong lane numbers, rejected high-numbered lane registers, or unnecessary spill code.
- Streaming-compatible builds are explicitly gated in some variants, which signals known mode interactions between the intrinsic family and SME/streaming assembly acceptance.
- Feature-specific pragmas mean failures may reflect assembler feature detection or target option plumbing rather than the intrinsic expander itself.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Build-mode signal: the file uses explicit `dg-do` directives to switch between assembly and compile coverage depending on whether the local assembler advertises the required AArch64 feature set.
- Feature signal: the emitted code is forced through `#pragma GCC target "+sve2p1"`, `#pragma GCC target "+sme2"`, so a passing test also confirms that target feature enablement reaches the parser and backend for this intrinsic family.
- Case coverage signal: 8 named wrapper(s) probe operand aliasing and encoding variants such as `bfmlslt_lane_0_f32_tied1`, `bfmlslt_lane_0_f32_tied2`, `bfmlslt_lane_0_f32_tied3`, `bfmlslt_lane_0_f32_untied`, `bfmlslt_lane_1_f32`, ....
