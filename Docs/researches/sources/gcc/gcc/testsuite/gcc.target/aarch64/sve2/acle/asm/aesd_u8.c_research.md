# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/aesd_u8.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly test for the `aesd_u8` intrinsic family. It verifies that both the typed ACLE entry points and the overloaded aliases lower to the expected instruction sequence, while also checking tied, untied, lane, scalar, or immediate operand forms present in the file.

## Important APIs/Data Structures
- Typed ACLE entry points: `svaesd_u8`
- Harness macros: `TEST_UNIFORM_Z` drives `aesd_u8_tied1`
- Primary expected mnemonics: `aesd`
- Register-shaping patterns: scalar/immediate values materialized with `mov` into vector elements

## Control Flow
- The file declares 3 independent macro-expanded test case(s). Each case is documented by a comment block that encodes the expected final assembly, then a `TEST_*` macro emits a wrapper function that performs the intrinsic call twice: once through the fully typed spelling and once through the overloaded shorthand.
- Macro families used here are `TEST_UNIFORM_Z`.
- Representative control-flow expectations: `aesd_u8_tied1` expects `aesd`; `aesd_u8_tied2` expects `aesd`; `aesd_u8_untied` expects `aesd`; `aesd`

## Dependencies
- Source-level dependency: `#include "test_sve_acle.h"` supplies the test harness macros, register conventions, and the `check-function-bodies` integration expected by these files.
- Target gating: uses target pragma `"+sve2-aes"`; contains a `dg-skip-if` guard for unsupported streaming-compatible builds; includes `test_sve_acle.h` for ACLE test macros and assembly-body checking support
- Toolchain dependency: the file relies on GCC parsing AArch64 SVE/SVE2 ACLE intrinsics and on DejaGnu directives embedded in comments to choose assemble-vs-compile behavior and post-process emitted assembly.

## Integration Points
- This source integrates with the GCC testsuite rather than product code. The `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the surrounding testsuite scans generated assembly for the regexes embedded above each test function.

## Risks
- These tests are brittle by design: small backend changes in register allocation, `movprfx` placement, or canonicalization can break regex-based assembly matching even when semantics stay correct.
- Streaming-compatible builds are explicitly gated in some variants, which signals known mode interactions between the intrinsic family and SME/streaming assembly acceptance.
- Feature-specific pragmas mean failures may reflect assembler feature detection or target option plumbing rather than the intrinsic expander itself.

## Test/Build Signals
- Primary success signal: `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` matches every generated wrapper against the adjacent regex comment.
- Feature signal: the emitted code is forced through `#pragma GCC target "+sve2-aes"`, so a passing test also confirms that target feature enablement reaches the parser and backend for this intrinsic family.
- Case coverage signal: 3 named wrapper(s) probe operand aliasing and encoding variants such as `aesd_u8_tied1`, `aesd_u8_tied2`, `aesd_u8_untied`.
