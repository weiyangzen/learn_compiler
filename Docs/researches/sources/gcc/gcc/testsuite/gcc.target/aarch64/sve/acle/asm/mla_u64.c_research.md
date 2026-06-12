# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mla_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for predicated integer multiply-add on unsigned 64-bit elements. It verifies lowering of typed `svmla_u64_*` intrinsics and overloaded `svmla_*` aliases to `mla` or operand-reordered `mad` forms as required by the register ties in each case.

## Important APIs/Data Structures
Primary APIs are `svmla_u64_m`, `svmla_u64_z`, `svmla_u64_x`, scalar forms rooted at `svmla_n_u64_*`, and overloaded aliases `svmla_m`, `svmla_z`, `svmla_x`, wrapped by `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`. The core vector type is `svuint64_t` with predicate `p0`; scalar operands are introduced from `x0` or immediate splats such as `11`.

## Control Flow
The file is a 28-wrapper matrix spanning merge (`_m`), zeroing (`_z`), and passthrough (`_x`) modes, with vector-vector, scalar-register, and scalar-immediate operands. The meaningful control behavior is operand tying: zeroing paths need `movprfx`, some accumulator layouts canonicalize to `mad` instead of `mla`, and untied scalar `_x` cases can materialize the scalar directly into the destination before the arithmetic instruction.

## Dependencies
The only explicit source dependency is `test_sve_acle.h`, which provides the wrapper macros and ACLE declarations. Assembly validation is driven by DejaGnu directives `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`, while the harness macros are responsible for surfacing `x0` and immediate values in the exact shapes the backend must lower.

## Integration Points
Each generated wrapper pairs a width-specific intrinsic with the overloaded alias, so one matched function body validates both ACLE naming paths and the backend instruction-selection contract. These files therefore sit directly at the integration boundary between overload resolution and AArch64 SVE register/operand canonicalization.

## Risks
The largest regression vector is accumulator canonicalization. A backend change can preserve arithmetic semantics but still fail these tests if it stops using `mad`, inserts or removes `movprfx`, or changes how scalar and immediate splats are formed in `_z` and `_x` modes.

## Test/Build Signals
The main signal is `check-function-bodies` over 28 wrappers. Coverage explicitly includes vector-vector, scalar-register, and immediate-`11` lowering across merge, zeroing, and passthrough predicate modes.

