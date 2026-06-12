# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/msb_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for floating-point `svmsb` lowering on 64-bit floating-point elements. It verifies typed ``svmsb_f64_*`` intrinsics and overloaded `svmsb_*` aliases across merge, zeroing, passthrough, scalar-register, scalar-immediate, and fully-active predicate forms.

## Important APIs/Data Structures
Primary APIs are `svmsb_f64_m`, `svmsb_f64_z`, `svmsb_f64_x`, scalar forms rooted at `svmsb_n_f64_*`, and overloaded aliases `svmsb_m`, `svmsb_z`, `svmsb_x`, wrapped by `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`. Important data include `svfloat64_t`, predicate `p0`, fully-active predicates from `svptrue_b64()`, scalar register `d4`, and the immediate constant `2`.

## Control Flow
The file expands to 35 wrappers. `_m` cases check plain predicated arithmetic, `_z` cases validate `movprfx` zeroing prefixes, `_x` cases validate passthrough behavior, and `ptrue_*` wrappers check the fully-active path. Operand permutations intentionally force GCC to choose between `fmsb` and the alternate `fmls` form depending on where the accumulator resides.

## Dependencies
The only explicit include is `test_sve_acle.h`, which provides ACLE declarations, `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`, and predicate helpers such as `svptrue_b64`. Build/test integration is controlled by DejaGnu directives `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
Each wrapper validates both a type-specific intrinsic and the overloaded alias against one assembly regex. These files therefore connect ACLE overload resolution, predicate semantics, scalar/immediate lowering, and backend fused floating-point instruction selection in one place.

## Risks
The fragile points are operand canonicalization and scalar/immediate lowering. Backend changes that choose `fmls` in a different aliasing case, materialize predicates on fully-active paths, or replace an immediate form with explicit setup can break the assembly contract even when the computed result is unchanged.

## Test/Build Signals
The primary signal is `check-function-bodies` over 35 wrappers. Coverage spans `_m`, `_z`, `_x`, `ptrue_*`, scalar-register, and immediate-`2` forms, so failures usually localize quickly to either register tying or floating-point constant handling.

