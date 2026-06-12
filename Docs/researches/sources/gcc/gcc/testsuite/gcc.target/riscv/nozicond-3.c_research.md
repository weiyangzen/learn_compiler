# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/nozicond-3.c

## Purpose
Checks that the backend still picks a branchless sign/constant-materialization sequence without relying on explicit Zicond conditional-zero instructions.

## Important APIs/Data Structures
Key symbols: foo1.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are foo1.

## Dependencies
- DejaGnu directives: dg-additional-options "-march=rv64gc_zicond -mabi=lp64d -mbranch-cost=4".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-additional-options "-march=rv64gc_zicond -mabi=lp64d -mbranch-cost=4"
- validation directives: { dg-final { scan-assembler-times {srai\t} 2 } } ; { dg-final { scan-assembler-times {srli\t} 1 } } ; { dg-final { scan-assembler-times {add\t} 1 } } ; { dg-final { scan-assembler-not {czero} } }
