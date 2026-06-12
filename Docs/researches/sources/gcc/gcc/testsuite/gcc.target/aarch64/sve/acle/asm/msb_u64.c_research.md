# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/msb_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for predicated integer `msb` on unsigned 64-bit elements. It checks that `svmsb_u64_*`, `svmsb_n_u64_*`, and overloaded `svmsb_*` entry points lower to `msb` or alternate canonical `mls` forms depending on operand placement.

## Important APIs/Data Structures
Primary APIs are `svmsb_u64_m`, `svmsb_u64_z`, `svmsb_u64_x`, scalar forms rooted at `svmsb_n_u64_*`, and overloaded aliases `svmsb_m`, `svmsb_z`, `svmsb_x`, wrapped by `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`. The core vector type is `svuint64_t` with predicate `p0`; scalar operands are introduced from `x0` or immediate `11` splats.

## Control Flow
The file follows the same 28-wrapper grid as the other integer arithmetic tests: `_m`, `_z`, and `_x` modes with vector-vector, scalar-register, and scalar-immediate operands. Several zeroing and passthrough cases intentionally expect `mls` rather than `msb`, so these wrappers are checking GCC operand canonicalization as much as raw opcode selection.

## Dependencies
The only explicit dependency is `test_sve_acle.h` for macros and ACLE declarations. Assembly validation is driven by DejaGnu directives `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`, and the harness macros surface `x0` and immediate values in the exact shapes the backend must lower.

## Integration Points
Each wrapper validates both a type-specific intrinsic and the overloaded alias, so one matched body proves frontend overload resolution and backend canonical instruction choice agree. These files therefore sit directly on the boundary between ACLE naming and AArch64 integer multiply-subtract lowering.

## Risks
The main fragility is operand ordering. A backend change that preserves arithmetic semantics but prefers `mls` where the regex expects `msb`, or that changes `movprfx` insertion in `_z` or `_x` modes, will fail these assembly contracts.

## Test/Build Signals
The primary signal is `check-function-bodies` over 28 wrappers. Coverage explicitly spans merge, zeroing, passthrough, scalar-register, and immediate-`11` lowering.

