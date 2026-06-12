# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/acge_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for absolute compare greater-or-equal on 64-bit floating-point lanes. It validates that typed and overloaded intrinsics lower to the intended instruction forms encoded in the comment regexes.

## Important APIs/Data Structures
Primary entry points are `svacge, svacge_f64, svacge_n_f64` with macro scaffolding from `TEST_COMPARE_Z, TEST_COMPARE_ZD`. Key data shapes are `svfloat64_t` plus implicit predicate registers (`p0`, `p1`, `p3`) and vector registers (`z0`, `z1`, `z2`). The file itself does not define these macros or types; it references them through `test_sve_acle.h`.

## Control Flow
Each compare case writes to a predicate result and is expressed declaratively through `TEST_COMPARE_*` macros. The source alternates tied and untied predicate inputs plus scalar-literal forms, allowing the compiler to choose equivalent compare mnemonics while still matching one of the sanctioned regex branches in the comment block.

## Dependencies
The only explicit source-level dependency is `#include "test_sve_acle.h"`, which supplies the `TEST_*` harness macros and ACLE declarations used by this file. Build orchestration is driven by DejaGnu directives embedded in leading comments: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
The file integrates three layers: ACLE typed intrinsics, the generic overloaded aliases, and GCC’s `check-function-bodies` assembly matcher. Each named case is a small contract asserting that the frontend call shape, predicate mode, and operand ties map onto a specific AArch64 SVE encoding pattern.

## Risks
The compare files intentionally allow multiple equivalent mnemonics, so backend changes must preserve one of the sanctioned alternatives rather than a single textual spelling.

## Test/Build Signals
The primary pass/fail signal is the `dg-final` `check-function-bodies` scan, which compares each macro-generated function against the regex comment immediately above it. Source-level coverage is broad for this file: 5 named test case(s) and expected instructions such as `facge, facle, fmov, mov, movi, ret`.
