# Research: sources/binutils-gdb/sim/testsuite/bfin/nshift.s

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/nshift.s`
- Purpose/integration: reproduces ACP 5.18 shift-count bug around large shift values.
- Key mechanics: applies `>>>=`, `>>=`, and `<<=` with shift count `0x20` and checks that results collapse correctly instead of using an unmasked or wrong count.
- Risks/study notes: this is a count-masking regression; simple but high-signal for shifter decode bugs.
