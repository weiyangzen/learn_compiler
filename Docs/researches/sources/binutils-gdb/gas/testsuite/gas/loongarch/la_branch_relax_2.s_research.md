# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/la_branch_relax_2.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/la_branch_relax_2.s`
Purpose: boundary-value branch-range test. Important symbols/config: spaced labels `.L1`..`.L5` and comments marking min/max/out-of-range immediates for `beq` and `beqz`. Dependencies/integration: checks exact branch offset cutoff behavior. Risks/study notes: this is the best small file for learning LoongArch branch range endpoints.
