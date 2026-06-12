# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/pr-crossing-jump-3.c

## Purpose
Regression test for GCC RISC-V bug pr-crossing-jump-3 that preserves a reduced reproducer and checks the backend or front end behavior expected after the fix.

## Important APIs/Data Structures
The file mostly relies on a tiny standalone function set plus embedded DejaGnu directives rather than reusable APIs.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-O2".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-O2"
- validation directives: { dg-final { scan-assembler-not "jump\\t\\.L\[0-9\]+,ra" } }
