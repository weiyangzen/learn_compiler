# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_f16_notrap.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for predicated floating-point multiply on 16-bit floating-point elements. It validates type-specific `svmul_f16_*` intrinsics and overloaded `svmul_*` aliases across vector, scalar, immediate, and fully-active predicate forms. It also adds `-fno-trapping-math`, so it specifically guards the non-trapping floating-point configuration.

## Important APIs/Data Structures
Primary APIs are `svmul_f16_m`, `svmul_f16_z`, `svmul_f16_x`, scalar forms rooted at `svmul_n_f16_*`, and overloaded aliases `svmul_m`, `svmul_z`, `svmul_x`, wrapped by `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`. Important data include `svfloat16_t`, predicate `p0`, fully-active predicates from `svptrue_b16()`, scalar register `h4`, and immediate constants `1`, `0.5`, and `2`.

## Control Flow
The file expands into a 42-wrapper matrix covering merge (`_m`), zeroing (`_z`), passthrough (`_x`), scalar-register splats, scalar-immediate forms, and `ptrue_*` wrappers for fully-active predicates. The substantive control behavior is whether GCC can keep a plain `fmul`, must add `movprfx`, or can fold fully-active predicate cases to simpler encodings without explicit predicate setup.

## Dependencies
The only explicit include is `test_sve_acle.h`, which supplies ACLE declarations, wrapper macros, and `svptrue` helpers. Build/test integration is controlled by DejaGnu directives `{ dg-additional-options "-fno-trapping-math" }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
Each wrapper validates a type-specific intrinsic and the overloaded alias against the same assembly regex. These files therefore integrate ACLE overload resolution, scalar/immediate lowering, predicate semantics, and backend SVE code generation in a single matrix.

## Risks
The fragile points are immediate folding and passthrough lowering. Backend changes that stop using immediate `fmul` forms for `0.5` or `2`, alter scalar splat formation, or materialize unnecessary predicates on fully-active paths will break these contracts.

## Test/Build Signals
The primary signal is `check-function-bodies` over 42 wrappers. Coverage explicitly spans merge, zeroing, passthrough, scalar-register, scalar-immediate, and fully-active predicate variants.

