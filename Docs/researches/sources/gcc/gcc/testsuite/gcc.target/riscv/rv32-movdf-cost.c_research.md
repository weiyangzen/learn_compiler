# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rv32-movdf-cost.c

## Purpose
Uses a small reduced source kernel to drive a specific RISC-V code-generation path and validate the resulting assembly or run-time behavior.

## Important APIs/Data Structures
Key symbols: foo.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are foo.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-march=rv32imafdc -mabi=ilp32d".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv32imafdc -mabi=ilp32d"
- validation directives: { dg-final { scan-assembler-not "fsd\t" } }
