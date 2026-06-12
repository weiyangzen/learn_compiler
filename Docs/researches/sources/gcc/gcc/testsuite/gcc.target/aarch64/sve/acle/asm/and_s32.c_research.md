# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/and_s32.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for bitwise and on signed 32-bit integer lanes. It validates that typed and overloaded intrinsics lower to the intended instruction forms encoded in the comment regexes.

## Important APIs/Data Structures
Primary entry points are `svand_m, svand_n_s32_m, svand_n_s32_x, svand_n_s32_z, svand_s32_m, svand_s32_x, svand_s32_z, svand_x` with macro scaffolding from `TEST_UNIFORM_Z, TEST_UNIFORM_ZX`. Key data shapes are `svint32_t` plus implicit predicate registers (`p0`, `p1`, `p3`) and vector registers (`z0`, `z1`, `z2`). The file itself does not define these macros or types; it references them through `test_sve_acle.h`.

## Control Flow
The file walks masked, zeroing, and `_x` variants for vector bitwise-and, mixing vector-vector and vector-scalar forms. It also checks constant-specialization paths where the compiler may replace generic `and` with narrower zero-extension idioms such as `uxtb` or `uxth` when the immediate mask permits it.

## Dependencies
The only explicit source-level dependency is `#include "test_sve_acle.h"`, which supplies the `TEST_*` harness macros and ACLE declarations used by this file. Build orchestration is driven by DejaGnu directives embedded in leading comments: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
The file integrates three layers: ACLE typed intrinsics, the generic overloaded aliases, and GCC’s `check-function-bodies` assembly matcher. Each named case is a small contract asserting that the frontend call shape, predicate mode, and operand ties map onto a specific AArch64 SVE encoding pattern.

## Risks
Incorrect tied/untied register analysis could insert or omit `movprfx`, breaking the regex without changing high-level semantics. Immediate-mask canonicalization is delicate here because the backend may legally prefer `uxtb`/`uxth` over a literal `and` for narrow masks.

## Test/Build Signals
The primary pass/fail signal is the `dg-final` `check-function-bodies` scan, which compares each macro-generated function against the regex comment immediately above it. Source-level coverage is broad for this file: 44 named test case(s) and expected instructions such as `and, mov, movprfx, ret, uxtb, uxth`.
