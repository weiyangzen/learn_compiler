# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/min_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 64-bit floating-point minimum. It verifies that typed `svmin_f64_*` entry points and overloaded `svmin_*` aliases lower to the exact `fmin` patterns described by the inline regexes.

## Important APIs/Data Structures
Primary APIs are the typed vector forms `svmin_f64_m`, `svmin_f64_z`, `svmin_f64_x`, the overloaded aliases `svmin_m/z/x`, and macro scaffolding from `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`. The key data structure is `svfloat64_t` plus predicate register `p0`; auxiliary scalar inputs come from double/float64_t and immediate literals where the file covers scalar forms. `.d` lane patterns in the regexes show the exact vector element width under test.

## Control Flow
The file walks `_m`, `_z`, and `_x` predicate behaviors, and for each one it covers tied and untied destination placements, scalar-register forms, and immediate constant forms. At the end, `svptrue_b64()` cases check the fully-active predicate shortcut path, allowing broad `... ptrue ...` regexes instead of pinning down every setup instruction. Floating-point constant cases distinguish immediates that can encode directly (such as `0.0` or `1.0`) from values like `2.0` that may require a separate `fmov` materialization.

## Dependencies
The only explicit source dependency is `#include "test_sve_acle.h"`, which supplies the ACLE declarations, the `TEST_*` macro harnesses, and the supporting typedefs used by the test cases. The file also depends on DejaGnu/GCC testsuite plumbing through the leading `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` directive, which turns the adjacent comment regexes into assembly assertions after compilation.

## Integration Points
The file integrates ACLE typing for `svfloat64_t`, overloaded intrinsic resolution, and AArch64 SVE instruction selection for pairwise minimum selection lowering. Each named function body is a narrow contract between the macro-generated C expression and the backend assembly matcher in the preceding comment block.

## Risks
The largest risk is silent instruction-shape drift: GCC can still compute a minimum while changing `movprfx` placement, destination reuse, or constant handling in a way that violates the intended SVE idiom. The floating-point constant cases are especially important here because they expose when a directly encodable literal starts spilling through a temporary `fmov` path.

## Test/Build Signals
The primary pass/fail signal is the `check-function-bodies` scan over the regex comments. This file contributes 40 named test function(s), covering representative labels such as `min_f64_m_tied1`, `min_f64_m_tied2`, and `ptrue_min_2_f64_x_untied`. Expected instruction vocabulary includes `fmin, fmov, mov, movprfx, ptrue, ret`.
