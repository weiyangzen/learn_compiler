# Research: sources/binutils-gdb/sim/frv/cpu.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/frv/cpu.c`
- Purpose: machine-generated accessor layer for FR-V CPU architectural fields.
- Important symbols/config: long series of `frvbf_h_*_{get,set}` functions covering PC/PSR/TBR pieces, general registers, FP registers, control/special registers, accumulators, and condition-code groups.
- Dependencies/integration: depends on generated CGEN macros like `CPU(...)`, `GET_H_*`, and `SET_H_*`; used by generated semantic code to manipulate CPU state through stable helper names.
- Risks: boilerplate volume makes manual auditing difficult; side effects are hidden in underlying macros, and not all setters are simple assignments (`frvbf_h_psr_s_set` delegates to `SET_H_PSR_S` rather than direct store).
- Study notes: this is generated glue, so it is best read as API surface over the underlying `SIM_CPU` state rather than as hand-written logic.
