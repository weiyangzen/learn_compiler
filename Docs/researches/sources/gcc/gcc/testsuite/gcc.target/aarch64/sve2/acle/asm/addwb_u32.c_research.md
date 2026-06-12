# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/addwb_u32.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `addwb_u32` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svaddwb_u32`, `svaddwb_n_u32`
- Harness macros: `TEST_DUAL_Z` drives `addwb_u32_tied1`; `TEST_DUAL_Z_REV` drives `addwb_u32_tied2`; `TEST_UNIFORM_ZX` drives `addwb_w0_u32_tied1`; `TEST_UNIFORM_Z` drives `addwb_11_u32_tied1`
- Primary expected mnemonics: `uaddwb`
- Register-shaping patterns: scalar/immediate values materialized with `mov` into vector elements

## Control Flow
- The file declares 7 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_UNIFORM_ZX`, `TEST_UNIFORM_Z`.
- Representative control-flow expectations: `addwb_u32_tied1` expects `uaddwb`; `addwb_u32_tied2` expects `uaddwb`; `addwb_u32_untied` expects `uaddwb`; `addwb_w0_u32_tied1` expects `uaddwb`; ...

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.
- Scalar/immediate forms depend on constant materialization into vector elements. Backend changes that route those values through different temporary registers may require synchronized regex updates.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Case coverage signal: 7 named wrapper(s) probe operand aliasing and encoding variants such as `addwb_u32_tied1`, `addwb_u32_tied2`, `addwb_u32_untied`, `addwb_w0_u32_tied1`, `addwb_w0_u32_untied`, ....
