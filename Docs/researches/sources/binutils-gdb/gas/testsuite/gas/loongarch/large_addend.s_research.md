# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/large_addend.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/large_addend.s`
Purpose: tests relocations with very large addends in PC-relative address construction. Important symbols/config: `%pc_hi20`, `%pc_lo12`, `%pc64_lo20`, `%pc64_hi12` against `_start+0x7fffabcd12345678`. Dependencies/integration: stresses expression width, addend preservation, and multi-insn relocation splitting. Risks/study notes: this is relocation plumbing, not instruction behavior.
