# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning.h

## Purpose
This file is a shared helper header in GCC's AArch64 testsuite. It drives a `compile` test. Because this is a header, its real purpose is to provide reusable declarations and macro-generated helper functions for sibling driver tests in the same directory.

## Important APIs/Data Structures
Named structures: S1, S2, S4, S8, S16, Sp, S1p, S2p, and 4 more Typedefs/vector aliases: x Preprocessor helpers: EXTRA, PARAMS, PARAMS_STACK, PARAMS_STDARG, CODE, CODE_STACK, CODE_STDARG, ARGS, ARGS_STACK, ARGS_STDARG Compiler builtins: __builtin_va_arg, __builtin_va_start Key functions or function families: __attribute__, g1, g2, g4, g8, g16, gp, g1p, g2p, g4p, g8p, g16p, and 22 more

## Control Flow
The header is organized around macro expansion: common parameter-list macros, code-body macros, and argument-list macros are reused to stamp out many near-identical caller/callee combinations. Observed structural cues in the source are return=36. Varargs handling is part of the control path, which is important because several of these ABI tests distinguish register, stack, and stdarg passing conventions.

## Dependencies
Direct includes: stdarg.h

## Integration Points
Within the listed subset this header feeds sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning-align16-O2.c, sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning-align32-O2-extra.c, sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning-align32-O2.c, sources/gcc/gcc/testsuite/gcc.target/aarch64/bitfield-abi-warning-align8-O2.c.

## Risks
ABI-adjacent builtins and varargs paths are historically fragile because small calling-convention changes can surface as backend regressions.

## Test/Build Signals
The file carries no explicit DejaGNU contract beyond being compiled in the AArch64 testsuite context.
