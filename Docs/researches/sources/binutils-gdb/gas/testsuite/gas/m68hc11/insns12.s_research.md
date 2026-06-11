# Research: sources/binutils-gdb/gas/testsuite/gas/m68hc11/insns12.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68hc11/insns12.s`
Purpose: 68HC12-specific instruction coverage. Important symbols/config: `call` variants with pages, special `emacs`, min/max/emax/emin families, `emul`, `etbl`, `rev`, `wav`. Dependencies/integration: tests opcode support plus complex addressing on extended instructions. Risks/study notes: the `call` matrix is especially useful because it mixes relocations and page operands.
