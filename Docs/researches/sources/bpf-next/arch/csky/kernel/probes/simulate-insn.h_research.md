# Research: sources/bpf-next/arch/csky/kernel/probes/simulate-insn.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/simulate-insn.h`
Declares opcode-match helpers and simulator prototypes through macros. `__CSKY_INSN_FUNCS` builds recognizers with compile-time mask/value sanity, and `CSKY_INSN_SET_SIMULATE` wires a decode hit to a simulator and `INSN_GOOD_NO_SLOT`. This is the pattern layer shared by decode and simulation.
