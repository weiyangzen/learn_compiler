# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/amin_f32.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `amin_f32` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svptrue_b32`
- Overloaded ACLE aliases: `svamin_f32_m`, `svamin_f32_m`, `svamin_f32_m`, `svamin_n_f32_m`, `svamin_n_f32_m`, `svamin_n_f32_m`, `svamin_n_f32_m`, `svamin_n_f32_m`, ...
- Harness macros: `TEST_UNIFORM_Z` drives `amin_f32_m_tied1`; `TEST_UNIFORM_ZD` drives `amin_s4_f32_m_tied1`
- Primary expected mnemonics: `famin`, `...`, `ptrue`
- Register-shaping patterns: scalar/immediate values materialized with `mov` into vector elements

## Control Flow
- The file declares 40 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`.
- Representative control-flow expectations: `amin_f32_m_tied1` expects `famin`; `amin_f32_m_tied2` expects `...`; `famin`; `amin_f32_m_untied` expects `...`; `famin`; `amin_s4_f32_m_tied1` expects `famin`; ...

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: uses target pragma `"+sve2+faminmax"`; uses target pragma `"+sme2"`; includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.
- Scalar/immediate forms depend on constant materialization into vector elements. Backend changes that route those values through different temporary registers may require synchronized regex updates.
- Streaming-compatible builds are explicitly gated in some variants, which signals known mode interactions between the intrinsic family and SME/streaming assembly acceptance.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Build-mode signal: the file uses explicit `dg-do` directives to switch between assembly and compile coverage depending on whether the local assembler advertises the required AArch64 feature set.
- Feature signal: the emitted code is forced through `#pragma GCC target "+sve2+faminmax"`, `#pragma GCC target "+sme2"`, so a passing test also confirms that target feature enablement reaches the parser and backend for this intrinsic family.
- Case coverage signal: 40 named wrapper(s) probe operand aliasing and encoding variants such as `amin_f32_m_tied1`, `amin_f32_m_tied2`, `amin_f32_m_untied`, `amin_s4_f32_m_tied1`, `amin_s4_f32_m_untied`, ....
