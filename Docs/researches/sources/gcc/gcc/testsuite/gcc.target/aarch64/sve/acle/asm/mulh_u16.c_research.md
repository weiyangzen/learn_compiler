# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_u16.c

## Purpose
This file tests unsigned 16-bit SVE high-half multiply. It verifies that ACLE `svmulh` calls lower to `umulh` rather than the signed `smulh` form.

## Important APIs/Data Structures
Key APIs are `svmulh_u16_m`, `svmulh_u16_z`, `svmulh_u16_x`, `svmulh_n_u16_m`, `svmulh_n_u16_z`, `svmulh_n_u16_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. The file uses `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. Important types are `svuint16_t` and scalar `uint16_t`.

## Control Flow
The file covers vector-vector, scalar-register, and immediate `11` high-half multiplies across `_m`, `_z`, and `_x` predicate modes. The regexes separately encode tied and untied cases so the backend’s `movprfx` and operand-order decisions remain testable.

## Dependencies
The only direct include is `test_sve_acle.h`. Final checking is performed by the common `check-function-bodies` DejaGnu directive.

## Integration Points
This file verifies the unsigned branch of the `svmulh` ACLE family and its integration with the SVE `umulh` instruction selector. It also confirms equivalence between typed and overloaded intrinsic spellings.

## Risks
Signed/unsigned confusion is the main semantic risk here, especially because the file structure closely mirrors the signed variants. The register-tie regexes are an additional maintenance risk if backend allocation strategy changes.

## Test/Build Signals
The primary signal is a successful `check-function-bodies` match over 21 functions. Expected assembly features `umulh`, `mov`, and `movprfx`.
