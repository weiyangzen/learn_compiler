# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/reg-s9.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/reg-s9.s`
Purpose: regression test for `$s9` register alias support. Important symbols/config: `addi.d $t0, $s9, 0`. Dependencies/integration: verifies ABI alias table includes `$s9`. Risks/study notes: tiny but important because alias omissions often only show up in CFI or hand-written asm.
