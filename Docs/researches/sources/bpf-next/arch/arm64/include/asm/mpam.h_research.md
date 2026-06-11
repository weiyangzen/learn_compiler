# Research: sources/bpf-next/arch/arm64/include/asm/mpam.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mpam.h`
- Purpose: arm64 MPAM context-switch support and per-CPU/task default/current state management.
- Key symbols/config: static key `mpam_enabled`, per-CPU `arm64_mpam_{default,current}`, global default `arm64_mpam_global_default`, register composition helper `__mpam_regval()`, and `mpam_thread_switch()` which writes `MPAM1_EL1`, optional `MPAMSM_EL1`, then `MPAM0_EL1`.
- Integration/risk/study: depends on `arm_mpam.h`, `jump_label`, `percpu`, `sched.h`, and `sysreg.h`; the comment about racing resctrl updates is the main correctness note because mixed PARTID/PMG pairs would mis-attribute cache/resource partitions.
