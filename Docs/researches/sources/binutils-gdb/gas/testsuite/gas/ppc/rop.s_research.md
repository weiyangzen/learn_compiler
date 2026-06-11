# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/rop.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/rop.s`
Purpose: positive coverage for POWER10 ROP-protection instructions that noop on older CPUs. Symbols/config: `hashst/hashchk/hashstp/hashchkp` with negative stack offsets `-8..-512`. Integration role: validates assembly of these mnemonics and their operand range. Risks/study: comment explains backward-compatible runtime behavior.
