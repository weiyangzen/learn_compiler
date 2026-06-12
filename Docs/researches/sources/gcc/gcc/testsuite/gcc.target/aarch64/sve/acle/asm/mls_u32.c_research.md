# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mls_u32.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for predicated integer multiply-subtract on unsigned 32-bit elements. It verifies that `svmls_u32_*`, `svmls_n_u32_*`, and overloaded `svmls_*` entry points lower to `mls` or canonical `msb` forms as operand ties change.

## Important APIs/Data Structures
Primary APIs are `svmls_u32_m`, `svmls_u32_z`, `svmls_u32_x`, scalar forms rooted at `svmls_n_u32_*`, and overloaded aliases `svmls_m`, `svmls_z`, `svmls_x`, wrapped by `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`. The central vector type is `svuint32_t` with predicate `p0`; scalar operands are introduced from `w0` or immediate `11` splats.

## Control Flow
The source forms a 28-wrapper matrix across `_m`, `_z`, and `_x` modes, vector-vector inputs, scalar-register inputs, and scalar-immediate inputs. The meaningful control behavior is operand canonicalization: some tied and untied cases keep `mls`, while others intentionally switch to `msb` once the accumulator is no longer in the destination position, with `movprfx` added where zeroing or passthrough rules require it.

## Dependencies
The only explicit dependency is `test_sve_acle.h` for macros and ACLE declarations. Assembly checking is orchestrated by DejaGnu directives `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`, and the harness macros surface `w0` and immediate values in the shapes the backend must lower.

## Integration Points
Each wrapper pairs a type-specific intrinsic with the overloaded alias, so one regex body validates both frontend naming paths and backend opcode choice. These files therefore exercise the seam between ACLE overload resolution and AArch64 integer multiply-subtract canonicalization.

## Risks
The main risk is drift in canonical `mls` versus `msb` selection. A backend change that preserves arithmetic semantics but chooses the alternate opcode, changes scalar splat formation, or inserts/removes `movprfx` in `_z` or `_x` modes will fail these contracts.

## Test/Build Signals
The primary signal is `check-function-bodies` over 28 wrappers. Coverage explicitly spans merge, zeroing, passthrough, scalar-register, and immediate-`11` forms.

