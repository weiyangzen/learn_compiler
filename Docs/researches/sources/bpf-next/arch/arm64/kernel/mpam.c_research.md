# Research: sources/bpf-next/arch/arm64/kernel/mpam.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/mpam.c`
Purpose: minimal arm64 MPAM CPU registration and CPU_PM restore support. Important symbols are static key `mpam_enabled`, per-CPU `arm64_mpam_default/current`, global `arm64_mpam_global_default`, PM notifier `mpam_pm_notifier()`, and init hook `arm64_mpam_register_cpus()`. Dependencies include MPAM sysregs, CPU PM notifier chain, per-CPU state, and generic MPAM requestor registration. Integration role: it restores per-CPU MPAM configuration after low-power transitions and registers system-wide MPAM limits early enough for later drivers. Risks are resume-time register reconstruction correctness, especially the split between `MPAM1_EL1`, `MPAMSM_EL1`, and `MPAM0_EL1`, and feature-conditional SME interaction. Study notes: this file is intentionally small; most policy likely lives in generic MPAM code and headers.
