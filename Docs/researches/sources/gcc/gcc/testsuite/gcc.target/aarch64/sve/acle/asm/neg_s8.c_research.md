# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_s8.c

## Purpose
This file tests signed 8-bit integer negate for SVE. It verifies that byte-lane `svneg` operations lower to the expected integer `neg` instruction forms.

## Important APIs/Data Structures
The tested APIs are `svneg_s8_m`, `svneg_s8_z`, `svneg_s8_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The harness macro is `TEST_UNIFORM_Z`, and the central data type is `svint8_t`.

## Control Flow
The file covers tied and untied cases for `_m`, `_z`, and `_x` modes. Each case checks whether the backend can negate in place or must create a new destination with `movprfx`.

## Dependencies
The file relies on `test_sve_acle.h` and on the usual `check-function-bodies` DejaGnu rule for assembly matching.

## Integration Points
This file connects ACLE byte-wide signed negate intrinsics to the backend SVE `neg` instruction. It also checks equivalence between typed and overloaded forms.

## Risks
Byte-lane operations can regress through shared narrow-integer lowering paths. The expected `movprfx` setup is also allocator-sensitive, so implementation changes may require regex maintenance.

## Test/Build Signals
The main signal is successful `check-function-bodies` matching across 8 functions. Expected instructions include `neg`, `mov`, and `movprfx`.
