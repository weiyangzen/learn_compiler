# Research: sources/binutils-gdb/sim/testsuite/bfin/push-pop.s

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/push-pop.s`
- Purpose/integration: generic push/pop regression across many single architectural registers, including accumulators, loop registers, return registers, and supervisor-only registers when allowed.
- Key mechanics: macro loads a known value, pushes, peeks `[SP]`, overwrites the register, pops, and verifies; uses `imm32` for normal regs and `dmm32` for special/MMR-like ones.
- Risks/study notes: broadest stack serialization test in the set; host/supervisor constraints are explicitly guarded with `BFIN_HOST`.
