# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/reg_subreg_costs.c

## Purpose
Uses a small reduced source kernel to drive a specific RISC-V code-generation path and validate the resulting assembly or run-time behavior.

## Important APIs/Data Structures
Key symbols: foo.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are foo.

## Dependencies
- local/system includes: stdint-gcc.h.
- DejaGnu directives: dg-require-effective-target rv64; dg-options "-march=rv64gc_zba".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: stdint-gcc.h.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-require-effective-target rv64 | dg-options "-march=rv64gc_zba"
- validation directives: { dg-final { scan-assembler-not "\\szext.w\\s" } }
