# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpm.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rrpm.s`
- Purpose/integration: Dual-destination combined scalar add/subtract test, e.g. `R0 = R0 + R0, R7 = R0 - R0 (NS)`, chaining through all registers. It validates same-cycle paired result generation from one source expression family.
- Notables/risks/study notes: This is particularly sensitive to operand read timing because the second destination in each line must see the architecturally correct pre-write source values. It is a good study file for Blackfin multi-result instruction semantics rather than for exotic arithmetic modes.
