# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_s16.c

## Purpose
This file validates signed 16-bit integer negate for SVE. It checks that ACLE `svneg` calls lower to integer `neg` rather than floating-point `fneg`.

## Important APIs/Data Structures
The important APIs are `svneg_s16_m`, `svneg_s16_z`, `svneg_s16_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The harness uses `TEST_UNIFORM_Z`, and the primary vector type is `svint16_t`.

## Control Flow
The file covers tied and untied cases for merge, zeroing, and `_x` predicate modes. The regex comments distinguish direct destination reuse from cases that require `movprfx`.

## Dependencies
The file depends on `test_sve_acle.h` and the shared DejaGnu `check-function-bodies` verifier.

## Integration Points
This test connects ACLE integer negate intrinsics to the SVE integer `neg` instruction. It also verifies that the overloaded APIs share the same lowering as the typed `s16` forms.

## Risks
Backend code shared with floating-point negate could accidentally select the wrong opcode family. As with other unary tests, register-allocation changes can alter the exact `movprfx` sequence the regex expects.

## Test/Build Signals
The pass signal is a successful `check-function-bodies` run across 8 functions. Expected instructions are `neg`, `mov`, and `movprfx`.
