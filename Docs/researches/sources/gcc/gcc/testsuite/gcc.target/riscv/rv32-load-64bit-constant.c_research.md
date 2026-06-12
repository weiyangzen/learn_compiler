# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rv32-load-64bit-constant.c

## Purpose
Acts as a focused GCC testsuite regression for a RISC-V target-specific compiler behavior described by the file name and embedded directives.

## Important APIs/Data Structures
The file mostly relies on a tiny standalone function set plus embedded DejaGnu directives rather than reusable APIs.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-march=rv32im -mabi=ilp32".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv32im -mabi=ilp32"
- validation directives: { dg-final { scan-assembler-not "lw\t" } }
