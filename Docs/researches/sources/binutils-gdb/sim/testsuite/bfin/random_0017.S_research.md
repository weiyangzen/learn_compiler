# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0017.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0017.S`
- Purpose/integration: accumulator arithmetic-right-shift `>>>` regression.
- Key mechanics: shifts `A0` and `A1` right by large immediates and checks sign-propagated results plus final `AN`.
- Risks/study notes: good narrow oracle for accumulator sign extension on right shifts.
