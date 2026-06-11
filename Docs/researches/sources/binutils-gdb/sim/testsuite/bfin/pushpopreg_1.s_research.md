# Research: sources/binutils-gdb/sim/testsuite/bfin/pushpopreg_1.s

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/pushpopreg_1.s`
- Purpose/integration: hand-written stack/register-save stress test mixing general registers, pointer registers, and accumulator halves.
- Key mechanics: performs large explicit push/pop sequences twice, poisons registers with `0xdead`, restores them, and later reinterprets stack slots through `A0.X/A0.W/A1.X/A1.W`.
- Risks/study notes: more stateful than macro tests; useful for spotting stack growth/order issues across heterogeneous register classes.
