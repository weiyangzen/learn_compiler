# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-e.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-e.s`
Purpose: relocation/disassembly test involving local labels `l1`, numeric label `1b`, and `.word` references with addends placed into a custom section. Important detail is the references to `g1`/`g1+8`, which are unresolved in the visible file; risk is preserving correct address bits and addends for MIPS16 code labels.
