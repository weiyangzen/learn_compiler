# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/bitfield-abi-warning.h

## Purpose
This file is a aarch64 target regression in GCC's testsuite and exists to freeze the behavior exercised by `bitfield-abi-warning`.

## Important APIs/data structures
- Function definitions present: g1, g2, g4, g8, g16, gp, and 27 more.
- Declared but externally satisfied interfaces: __attribute__, __builtin_va_start.
- Important data structures or typedef names: S1, S2, S4, S8, S16, Sp, and 5 more.
- Attributes or standard attributes exercised: aligned(ALIGN, aligned(1, aligned(2, aligned(4, aligned(8, aligned(16, and 7 more.
- Preprocessor fixtures: EXTRA, PARAMS, PARAMS_STACK, PARAMS_STDARG, CODE, CODE_STACK, and 4 more.
- Included helper surfaces: <stdarg.h>.

## Control flow
Executable flow is anchored by g1, g2, g4, g8, g16, gp, and 27 more. Visible control constructs include 36 return.

## Dependencies
Direct includes: <stdarg.h>. Compiler builtins referenced directly: __builtin_va_start, __builtin_va_arg.

## Integration points
- As a header fixture, the file is integrated by inclusion from a sibling `.cc` or `.c` driver rather than standing alone.

## Risks
The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 125 source lines.
