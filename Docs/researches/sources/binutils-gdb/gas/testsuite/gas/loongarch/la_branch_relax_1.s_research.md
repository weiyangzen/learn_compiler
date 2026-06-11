# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/la_branch_relax_1.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/la_branch_relax_1.s`
Purpose: tests branch-relaxation relocation generation over long distances. Important symbols/config: huge `.fill`, then many `R_LARCH_B16` and `R_LARCH_B21`-class branch mnemonics back to `.L1`. Dependencies/integration: ensures GAS emits relaxable relocations rather than immediate overflowing decisions too early. Risks/study notes: the comment annotations define the intended relocation classes.
