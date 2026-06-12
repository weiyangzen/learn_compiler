# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/movsiltu-ventana.c

## Purpose
Verifies RISC-V if-conversion for a scalar conditional move pattern so the backend emits a branchless select sequence for the comparison encoded in the test name and tuning suffix.

## Important APIs/Data Structures
Key symbols: movsiltu, int_t.
Data-bearing definitions: typedefs int_t.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are movsiltu.

## Dependencies
- DejaGnu directives: dg-require-effective-target rv64; dg-options "-march=rv64gc_xventanacondops -mtune=rocket -mbranch-cost=4 -fdump-rtl-ce1".

## Integration Points
- integrates with GCC RTL dump production so `scan-rtl-dump*` can confirm which if-conversion/noce path fired.
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- RTL pass naming or diagnostic text changes would break the dump-based checks even if code generation remains correct.

## Test/Build Signals
- mode/options: dg-require-effective-target rv64 | dg-options "-march=rv64gc_xventanacondops -mtune=rocket -mbranch-cost=4 -fdump-rtl-ce1"
- validation directives: { dg-final { scan-rtl-dump-times "Conversion succeeded on pass 1\\." 1 "ce1" } } ; { dg-final { scan-rtl-dump-times "if-conversion succeeded through noce_try_cmove" 1 "ce1" } } ; { dg-final { scan-assembler-times "\\s(?:sgtu|sltu)\\s" 1 } } ; { dg-final { scan-assembler-times "\\svt\\.maskc\\s" 1 } } ; { dg-final { scan-assembler-times "\\svt\\.maskcn\\s" 1 } } ; { dg-final { scan-assembler-not "\\s(?:seqz|snez)\\s" } } ; { dg-final { scan-assembler-not "\\s(?:bgeu|bgtu|bleu|bltu)\\s" } }
