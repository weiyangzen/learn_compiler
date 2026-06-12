# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/redundant-andi.c

## Purpose
Acts as a focused GCC testsuite regression for a RISC-V target-specific compiler behavior described by the file name and embedded directives.

## Important APIs/Data Structures
Key symbols: SV, MAGIC, I16, U16, sv, magic.
Data-bearing definitions: typedefs SV, MAGIC, I16, U16, I32, U32; structs sv, magic.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-march=rv64gcb -mabi=lp64".

## Integration Points
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv64gcb -mabi=lp64"
- validation directives: { dg-final { scan-assembler-not "andi\t" } }
