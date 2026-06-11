# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-branch.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-branch.s`
IA-64 data-violation (DV) detection case centered on branch behavior: predicated loads/moves into `gp`/`b6`, a `br.call`, then a back-branch to label `3`. The comments say the taken branch clears certain usages, so this integrates with GAS’s hazard analysis across branch variations and control-flow-sensitive resource liveness. Risk is subtlety: small model changes in DV analysis can flip expected results.
