# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-avx512f.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-avx512f.s`
Purpose: broad negative coverage for AVX-512F syntax/semantic errors. Important items: illegal `{sae}` on `mov`, bad mask/zeroing combinations, invalid broadcast counts, mask/zero on memory operands, bad gather/scatter addressing, wrong tuple/broadcast sizes, invalid decorator parsing in both syntaxes, and some BF16/unsigned-convert rejects. Integration role: parser and semantic checker hardening for EVEX decorators. Risks/study notes: dense file; study by grouping failures into decorators, broadcast tuple rules, masking, addressing, and operand-size mismatches.
