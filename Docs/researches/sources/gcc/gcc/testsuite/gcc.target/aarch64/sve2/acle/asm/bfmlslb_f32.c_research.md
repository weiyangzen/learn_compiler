# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/bfmlslb_f32.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `bfmlslb_f32` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svbfmlslb_f32`, `svbfmlslb_n_f32`
- Harness macros: `TEST_DUAL_Z` drives `bfmlslb_f32_tied1`; `TEST_DUAL_Z_REV` drives `bfmlslb_f32_tied2`; `TEST_DUAL_ZD` drives `bfmlslb_h7_f32_tied1`
- Primary expected mnemonics: `bfmlslb`
- Register-shaping patterns: `movprfx` for untied or retied destinations; scalar/immediate values materialized with `mov` into vector elements

## Control Flow
- The file declares 6 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZD`.
- Representative control-flow expectations: `bfmlslb_f32_tied1` expects `bfmlslb`; `bfmlslb_f32_tied2` expects `bfmlslb`; `bfmlslb_f32_tied3` expects `bfmlslb`; `bfmlslb_f32_untied` expects `bfmlslb`; ...

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: uses target pragma `"+sve2p1"`; uses target pragma `"+sme2"`; distinguishes assembler-capable SVE2.1 environments from compile-only fallback environments; includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.
- Scalar/immediate forms depend on constant materialization into vector elements. Backend changes that route those values through different temporary registers may require synchronized regex updates.
- Streaming-compatible builds are explicitly gated in some variants, which signals known mode interactions between the intrinsic family and SME/streaming assembly acceptance.
- Feature-specific pragmas mean failures may reflect assembler feature detection or target option plumbing rather than the intrinsic expander itself.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Build-mode signal: the file uses explicit `dg-do` directives to switch between assembly and compile coverage depending on whether the local assembler advertises the required AArch64 feature set.
- Feature signal: the emitted code is forced through `#pragma GCC target "+sve2p1"`, `#pragma GCC target "+sme2"`, so a passing test also confirms that target feature enablement reaches the parser and backend for this intrinsic family.
- Case coverage signal: 6 named wrapper(s) probe operand aliasing and encoding variants such as `bfmlslb_f32_tied1`, `bfmlslb_f32_tied2`, `bfmlslb_f32_tied3`, `bfmlslb_f32_untied`, `bfmlslb_h7_f32_tied1`, ....
