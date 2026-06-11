# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/raw-insn.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/raw-insn.s`
Purpose: tests raw `.word` instruction emission, including a deliberately unlikely encoding. Important symbols/config: `.word 0` and `.word 0xfeedf00d`. Dependencies/integration: ensures GAS leaves raw words untouched even if they are not valid instructions. Risks/study notes: this is binary-tooling-facing, not mnemonic parsing.
