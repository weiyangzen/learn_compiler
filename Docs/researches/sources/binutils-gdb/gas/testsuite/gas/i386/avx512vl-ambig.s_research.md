# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-ambig.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-ambig.s`
Purpose: tests Intel-syntax ambiguous memory operand size resolution for AVX512VL instructions. The key symbols are conversion mnemonics like `vcvtpd2dq` and `vcvtneps2bf16`, chosen because memory width is not obvious from the textual operand alone. Integration role is parser disambiguation; risk is wrong default width selection when masks are present.
