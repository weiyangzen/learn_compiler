# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/movsigeu-zicond.c

## Purpose
Verifies RISC-V if-conversion for a scalar conditional move pattern so the backend emits a branchless select sequence for the comparison encoded in the test name and tuning suffix.

## Important APIs/Data Structures
Key symbols: movsigeu, int_t.
Data-bearing definitions: typedefs int_t.

## Control Flow
DejaGnu compiles the translation unit and inspects assembler and/or RTL dump output in `dg-final` checks; primary entry points in this file are movsigeu.

## Dependencies
- No extra includes or helper declarations beyond what is embedded in the file; the main dependency is the GCC testsuite DejaGnu harness.

## Integration Points
- integrates with GCC RTL dump production so `scan-rtl-dump*` can confirm which if-conversion/noce path fired.
- integrates with the assembler-output validation phase via `scan-assembler*` directives.

## Risks
- mnemonic-count assertions can become brittle if instruction selection changes while preserving semantics.
- RTL pass naming or diagnostic text changes would break the dump-based checks even if code generation remains correct.

## Test/Build Signals
- validation directives: { dg-final { scan-rtl-dump-times "Conversion succeeded on pass 1\\." 1 "ce1" } } ; { dg-final { scan-rtl-dump-times "if-conversion succeeded through noce_try_cmove" 1 "ce1" } } ; { dg-final { scan-assembler-times "\\s(?:sgtu|sltu)\\s" 1 } } ; { dg-final { scan-assembler-times "\\sczero\\.eqz\\s" 1 } } ; { dg-final { scan-assembler-times "\\sczero\\.nez\\s" 1 } } ; { dg-final { scan-assembler-not "\\s(?:seqz|snez)\\s" } } ; { dg-final { scan-assembler-not "\\s(?:bgeu|bgtu|bleu|bltu)\\s" } }
