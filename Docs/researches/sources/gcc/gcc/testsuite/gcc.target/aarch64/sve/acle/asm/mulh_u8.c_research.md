# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_u8.c

## Purpose
This file validates unsigned 8-bit SVE high-half multiply lowering. It ensures that `svmulh` byte operations lower to `umulh` and preserve the expected predication setup.

## Important APIs/Data Structures
Key APIs are `svmulh_u8_m`, `svmulh_u8_z`, `svmulh_u8_x`, `svmulh_n_u8_m`, `svmulh_n_u8_z`, `svmulh_n_u8_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. The harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. Important types are `svuint8_t` and scalar `uint8_t`.

## Control Flow
The file covers vector-vector, scalar-register, and immediate `11` forms in `_m`, `_z`, and `_x` modes. Tied and untied cases verify whether the destination can be reused directly or must be seeded with `movprfx`.

## Dependencies
`test_sve_acle.h` provides the macros and declarations used by the file. The DejaGnu `check-function-bodies` directive performs the final assembly verification.

## Integration Points
This is the byte-width unsigned branch of the `svmulh` tests, connecting ACLE APIs to the SVE `umulh` instruction family. It also checks the overloaded aliases against the explicitly typed forms.

## Risks
Byte-width high-half operations are uncommon and easy to regress through shared backend code. The exact setup pattern is also allocator-sensitive, so tied/untied regexes can fail even for semantically equivalent code.

## Test/Build Signals
The file passes when `check-function-bodies` matches all 21 generated functions. Expected instructions include `umulh`, `mov`, and `movprfx`.
