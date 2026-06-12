# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rv32e_stack.c

## Purpose
Exercises compact prologue/epilogue generation or RV32E-specific calling-convention details under compressed push/pop support.

## Important APIs/Data Structures
Key symbols: callPrintInts.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are callPrintInts.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-O0 -march=rv32e -mabi=ilp32e -fomit-frame-pointer".
- externally provided functions/types referenced from this TU: getInt, PrintInts.

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-O0 -march=rv32e -mabi=ilp32e -fomit-frame-pointer"
- validation directives: { dg-final { scan-assembler-not "addi	sp,sp,-16" } }
