# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_s32.c

## Purpose
This file tests signed 32-bit SVE integer negate lowering. It ensures ACLE negate intrinsics map cleanly to integer `neg`.

## Important APIs/Data Structures
The key APIs are `svneg_s32_m`, `svneg_s32_z`, `svneg_s32_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The harness macro is `TEST_UNIFORM_Z`, and the main data type is `svint32_t`.

## Control Flow
The file contains tied and untied cases for `_m`, `_z`, and `_x` modes. Each regex comment encodes whether `movprfx` is required to prepare the destination before issuing `neg`.

## Dependencies
`test_sve_acle.h` provides the macros and declarations. Assembly validation uses `check-function-bodies`.

## Integration Points
This file joins ACLE signed integer negate with the AArch64 SVE integer `neg` instruction. It also verifies parity between typed and overloaded spellings.

## Risks
Unary integer operations are simple, but they are sensitive to register-tie setup and shared lowering logic. A refactor that unifies integer and floating-point negate paths could create opcode-selection regressions here.

## Test/Build Signals
The file passes when `check-function-bodies` matches all 8 functions. Expected assembly includes `neg`, `mov`, and `movprfx`.
