# Research: sources/bpf-next/arch/csky/kernel/probes/simulate-insn.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/simulate-insn.c`
Implements software simulation for the branch/jump/jsr/lrw/pop and conditional branch instructions that probes do not single-step in a slot. The helper register accessors abstract pt_regs layout, and each `simulate_*` mutates `pc`, `lr`, `usp`, or general registers to match architectural behavior. This is critical to safe probing of control-flow instructions; risk is semantic drift from real hardware, especially across ABIv2-specific `exregs` handling and PC-relative literal loads.
