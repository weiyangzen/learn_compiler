# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/lvz-lbt.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/lvz-lbt.s`
Purpose: combined-feature smoke test for LVZ and LBT extensions together. Important symbols/config: virtualization CSR ops followed by the large LBT instruction set. Dependencies/integration: checks that multiple optional extension namespaces coexist in one assembly mode. Risks/study notes: useful for feature-flag interaction, not for unique mnemonics beyond its component files.
