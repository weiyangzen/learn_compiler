# Research: sources/bpf-next/arch/riscv/include/asm/switch_to.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/switch_to.h`
Task context-switch helpers for FPU, vector, envcfg, and icache handling. Important symbols are `fstate_*`, `has_fpu()`, `envcfg_update_bits`, `switch_to_should_flush_icache()`, and the `switch_to` macro sequencing FPU/vector save-restore, optional icache flush, envcfg write, and low-level `__switch_to`. Integration role is scheduler context switching; risk is high because it coordinates lazy state protocols across optional ISA features.
