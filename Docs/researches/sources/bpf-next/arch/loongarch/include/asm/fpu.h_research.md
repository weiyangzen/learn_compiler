# Research: sources/bpf-next/arch/loongarch/include/asm/fpu.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/fpu.h`
High-level FPU/LSX/LASX ownership and save/restore management. It declares assembly backends, exposes ownership/enable checks, handles thread flags (`TIF_USEDFPU`, `TIF_USEDSIMD`, live-context flags), and provides inline transitions such as `own_fpu()`, `lose_fpu()`, `save_fpu_regs()`, `enable_lsx()`, and `enable_lasx()`. This is a critical context-switch/trap subsystem; main risks are preemption/ownership races and the split between compile-time feature configs and runtime `cpu_has_*` checks.
