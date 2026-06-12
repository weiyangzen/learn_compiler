# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/packh64.c

## Purpose
Exercises pattern recognition for Zbkb/Zbb packing instructions by expressing the operation in portable C and scanning for the canonical packed instruction form.

## Important APIs/Data Structures
The file mostly relies on a tiny standalone function set plus embedded DejaGnu directives rather than reusable APIs.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- local/system includes: packh32.c.
- DejaGnu directives: dg-do compile; dg-options "-O2 -march=rv64gc_zbkb -mabi=lp64".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.
- reuses neighboring testsuite helpers: packh32.c.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-O2 -march=rv64gc_zbkb -mabi=lp64"
- validation directives: { dg-final { scan-assembler-times "\\spackh\\s" 1 } }
