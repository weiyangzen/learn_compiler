# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/packw.c

## Purpose
Exercises pattern recognition for Zbkb/Zbb packing instructions by expressing the operation in portable C and scanning for the canonical packed instruction form.

## Important APIs/Data Structures
Key symbols: foo1.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are foo1.

## Dependencies
- local/system includes: stdint-gcc.h.
- DejaGnu directives: dg-do compile; dg-options "-O2 -march=rv64gc_zbkb -mabi=lp64".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: stdint-gcc.h.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-O2 -march=rv64gc_zbkb -mabi=lp64"
- validation directives: { dg-final { scan-assembler-times "\\spackw\\s" 1 } } ; { dg-final { scan-assembler-not "\\ssext\\s" } }
