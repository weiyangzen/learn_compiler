# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/operand-modifiers.c

## Purpose
This MSP430 testsuite file targets target backend code generation. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. File-scope state under observation: `volatile unsigned long mem16 = MEM16_VAL`; `volatile unsigned long mem32 = MEM32_VAL`; `volatile unsigned long long mem64 = MEM64_VAL`; `unsigned int word0, word1, word2, word3`; `unsigned char byte0, byte1, byte2, byte3, byte4, byte5, byte6, byte7`; `return 1`. Macros/constants steering the scenario include `MEM16_VAL`, `MEM32_VAL`, `MEM64_VAL`, `CONST16_VAL`, `CONST32_VAL`, `CONST64_VAL`, `REG32_VAL`, `REG64_VAL`.

## Control Flow
`main` is driven by inline assembly, using explicit registers, labels, or clobbers to expose backend behavior.

## Dependencies
System/toolchain includes: `<stdio.h>`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do run }.
