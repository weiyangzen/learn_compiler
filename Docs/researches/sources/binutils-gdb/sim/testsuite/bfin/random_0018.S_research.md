# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0018.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0018.S`
- Purpose/integration: mixed register and accumulator `>>>` regressions, including vector and signed-halfword forms.
- Key mechanics: tests `R?.H = R?.H >>> imm`, `R? = R? >>> imm (V)`, and `A0 = A0 >>> imm`.
- Risks/study notes: this file is useful when narrowing whether a right-shift bug is scalar, vector, halfword, or accumulator-specific.
