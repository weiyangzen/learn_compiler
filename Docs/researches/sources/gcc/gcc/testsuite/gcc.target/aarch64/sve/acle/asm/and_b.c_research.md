# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/and_b.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for bitwise and on predicate bits. It validates that typed and overloaded intrinsics lower to the intended instruction forms encoded in the comment regexes.

## Important APIs/Data Structures
Primary entry points are `svand_b_z, svand_z` with macro scaffolding from `TEST_UNIFORM_P`. Key data shapes are `` plus implicit predicate registers (`p0`, `p1`, `p3`) and vector registers (`z0`, `z1`, `z2`). The file itself does not define these macros or types; it references them through `test_sve_acle.h`.

## Control Flow
The source consists of three predicate-result cases covering tied and untied operand placement. Each case is a single `TEST_UNIFORM_P` expansion that should emit one `and` on predicate registers and return without extra moves.

## Dependencies
The only explicit source-level dependency is `#include "test_sve_acle.h"`, which supplies the `TEST_*` harness macros and ACLE declarations used by this file. Build orchestration is driven by DejaGnu directives embedded in leading comments: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
The file integrates three layers: ACLE typed intrinsics, the generic overloaded aliases, and GCC’s `check-function-bodies` assembly matcher. Each named case is a small contract asserting that the frontend call shape, predicate mode, and operand ties map onto a specific AArch64 SVE encoding pattern.

## Risks
Most regressions would come from backend instruction-selection or register-allocation changes that still compile but no longer satisfy the intended assembly contract.

## Test/Build Signals
The primary pass/fail signal is the `dg-final` `check-function-bodies` scan, which compares each macro-generated function against the regex comment immediately above it. Source-level coverage is broad for this file: 3 named test case(s) and expected instructions such as `and, ret`.
