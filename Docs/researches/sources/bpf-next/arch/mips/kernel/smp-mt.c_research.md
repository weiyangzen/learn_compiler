# Research: sources/bpf-next/arch/mips/kernel/smp-mt.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/smp-mt.c`
- Purpose: SMP backend for classic MIPS MT/SMVP systems, mapping TCs to VPEs and booting secondaries via MT control registers.
- Important symbols: `smvp_copy_vpe_config()`, `smvp_vpe_init()`, `smvp_tc_init()`, `vsmp_smp_setup()`, `vsmp_boot_secondary()`, `vsmp_init_secondary()`, `vsmp_smp_finish()`, and exported `vsmp_smp_ops`.
- Configuration behavior: only meaningful when `cpu_has_mipsmt`; `CONFIG_MIPS_MT_FPAFF` populates the mask of CPUs with usable FP resources.
- Dependencies/integration: uses MT register accessors (`settc`, `dvpe`, `evpe`, VPE/TC config registers), generic MIPS SMP hooks, `smp_bootstrap`, and task stack/thread-info placement for SP/GP handoff.
- Risks: assumes near 1:1 TC=>VPE startup and manipulates privileged MT configuration state directly; ordering around `MVPCONTROL_VPC`, `TCSTATUS`, and `VPECONF0_VPA` is hardware-sensitive.
- Study notes: compared to CPS, this is a much more direct “configure hardware threads then release them” backend.
