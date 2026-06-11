# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp16-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-amx-fp16-bad.s`
Uses `.insn` to encode illegal `tdpfp16ps` variants with wrong VEX bits; role is byte-level constraint checking for AMX-FP16; risk is prefix-field validation drift.
