# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/maxnm_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 64-bit floating numeric maximum. It checks `svmaxnm_f64_*` together with overloaded `svmaxnm_*`, making sure GCC chooses `fmaxnm`-based lowering rather than the ordinary `fmax` path when NaN-handling semantics differ.

## Important APIs/Data Structures
Primary APIs are the typed vector forms `svmaxnm_f64_m`, `svmaxnm_f64_z`, `svmaxnm_f64_x`, the overloaded aliases `svmaxnm_m/z/x`, and macro scaffolding from `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`. The key data structure is `svfloat64_t` plus predicate register `p0`; auxiliary scalar inputs come from double/float64_t and immediate literals where the file covers scalar forms. `.d` lane patterns in the regexes show the exact vector element width under test.

## Control Flow
The file walks `_m`, `_z`, and `_x` predicate behaviors, and for each one it covers tied and untied destination placements, scalar-register forms, and immediate constant forms. At the end, `svptrue_b64()` cases check the fully-active predicate shortcut path, allowing broad `... ptrue ...` regexes instead of pinning down every setup instruction. Floating-point constant cases distinguish immediates that can encode directly (such as `0.0` or `1.0`) from values like `2.0` that may require a separate `fmov` materialization.

## Dependencies
The only explicit source dependency is `#include "test_sve_acle.h"`, which supplies the ACLE declarations, the `TEST_*` macro harnesses, and the supporting typedefs used by the test cases. The file also depends on DejaGnu/GCC testsuite plumbing through the leading `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` directive, which turns the adjacent comment regexes into assembly assertions after compilation.

## Integration Points
The file integrates ACLE typing for `svfloat64_t`, overloaded intrinsic resolution, and AArch64 SVE instruction selection for numeric maximum lowering that prefers non-NaN semantics. Each named function body is a narrow contract between the macro-generated C expression and the backend assembly matcher in the preceding comment block.

## Risks
The key risk is conflating `fmaxnm` with ordinary `fmax`, especially after combine or canonicalization passes. The file also protects against register-allocation changes that add or remove `movprfx` or that materialize constants less efficiently than expected.

## Test/Build Signals
The primary pass/fail signal is the `check-function-bodies` scan over the regex comments. This file contributes 40 named test function(s), covering representative labels such as `maxnm_f64_m_tied1`, `maxnm_f64_m_tied2`, and `ptrue_maxnm_2_f64_x_untied`. Expected instruction vocabulary includes `fmaxnm, fmov, mov, movprfx, ptrue, ret`.
