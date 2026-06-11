# Research: sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f.s`
Purpose: base Loongson 2F opcode suite covering conditional moves, `.g` arithmetic, fused FP ops, and paired-single instructions, but not the separate MMI block. Study note: it complements `loongson-2f-mmi.s` and the workaround-specific files; risk is incomplete separation between base 2F and MMI feature flags.
