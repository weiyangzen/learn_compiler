# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/mul_f5_muldef.c

## Purpose
This program used to result in a multiple definition error: libmul_f5.a(lib2hw_mul_f5.o): In function `__mulhi2_f5': (.text.__mulhi2_f5+0x0): multiple definition of `__mspabi_mpyi' libgcc.a(mpy.o):mpy.c:(.text.__mulhi3+0x0): first defined here Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Builtin or runtime touchpoints: `__mspabi_mpyi`.

## Control Flow
`main` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
System/toolchain includes: `<stdio.h>`. Option-sensitive behavior is driven by `{ dg-options "-mhwmult=f5series" }`. MSP ABI helper entry points are expected from libgcc/runtime support rather than this source file.

## Integration Points
The file plugs directly into the MSP430 backend path for MSP ABI helper selection.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do link }. Options: { dg-options "-mhwmult=f5series" }.
