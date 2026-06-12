# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_u32.c

## Purpose
This file validates unsigned 32-bit SVE high-half multiply lowering. It ensures GCC uses `umulh` with the correct predication and operand-setup rules.

## Important APIs/Data Structures
The main APIs are `svmulh_u32_m`, `svmulh_u32_z`, `svmulh_u32_x`, `svmulh_n_u32_m`, `svmulh_n_u32_z`, `svmulh_n_u32_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. Harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. The important types are `svuint32_t` and scalar `uint32_t`.

## Control Flow
The file spans merge, zeroing, and `_x` cases for vector-vector, scalar-register, and immediate `11` operands. Tied and untied destinations are all represented explicitly in the regex comments, making register-seeding behavior part of the test surface.

## Dependencies
`test_sve_acle.h` provides the macro framework and declarations. The build-time signal comes from the file’s `check-function-bodies` directive.

## Integration Points
This file checks the mapping from ACLE unsigned high-half multiply intrinsics to AArch64 SVE `umulh`. It also verifies that overload-based spellings do not diverge from the typed API path.

## Risks
The major risk is accidental signed/unsigned crossover in backend lowering. A secondary risk is that allocator or `movprfx` policy changes can break the strict regexes around tied and untied cases.

## Test/Build Signals
The file passes when `check-function-bodies` matches all 21 generated cases. Expected instructions include `umulh`, `mov`, and `movprfx`.
