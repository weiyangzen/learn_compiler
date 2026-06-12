# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/max_u32.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 32-bit unsigned integer maximum. It verifies that typed `svmax_u32_*` entry points and overloaded `svmax_*` aliases lower to the exact `umax` patterns described by the inline regexes.

## Important APIs/Data Structures
Primary APIs are the typed vector forms `svmax_u32_m`, `svmax_u32_z`, `svmax_u32_x`, the overloaded aliases `svmax_m/z/x`, and macro scaffolding from `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`. The key data structure is `svuint32_t` plus predicate register `p0`; auxiliary scalar inputs come from uint32_t and immediate literals where the file covers scalar forms. `.s` lane patterns in the regexes show the exact vector element width under test.

## Control Flow
The file walks `_m`, `_z`, and `_x` predicate behaviors, and for each one it covers tied and untied destination placements, scalar-register forms, and immediate constant forms. Integer constant cases deliberately straddle the immediate encoding boundary so the test can distinguish direct element-immediate forms from fallback materialization through a temporary vector register.

## Dependencies
The only explicit source dependency is `#include "test_sve_acle.h"`, which supplies the ACLE declarations, the `TEST_*` macro harnesses, and the supporting typedefs used by the test cases. The file also depends on DejaGnu/GCC testsuite plumbing through the leading `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` directive, which turns the adjacent comment regexes into assembly assertions after compilation.

## Integration Points
The file integrates ACLE typing for `svuint32_t`, overloaded intrinsic resolution, and AArch64 SVE instruction selection for pairwise maximum selection lowering. Each named function body is a narrow contract between the macro-generated C expression and the backend assembly matcher in the preceding comment block.

## Risks
The largest risk is silent instruction-shape drift: GCC can still compute a maximum while changing `movprfx` placement, destination reuse, or constant handling in a way that violates the intended SVE idiom. The immediate-boundary cases are especially important here because they expose when the backend stops using encodable lane immediates.

## Test/Build Signals
The primary pass/fail signal is the `check-function-bodies` scan over the regex comments. This file contributes 27 named test function(s), covering representative labels such as `max_u32_m_tied1`, `max_u32_m_tied2`, and `max_m2_u32_x`. Expected instruction vocabulary includes `mov, movprfx, ret, umax`.
