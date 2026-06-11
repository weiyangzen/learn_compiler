# Research: sources/bpf-next/arch/powerpc/platforms/85xx/smp.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/smp.c`
- Purpose/role: main 85xx SMP bring-up, timebase handoff, hotplug, and kexec coordination for e500/QorIQ-class systems.
- Key symbols/deps: `struct epapr_spin_table`, `smp_85xx_start_cpu()`, `smp_85xx_kick_cpu()`, `mpc85xx_give_timebase()/take_timebase()`, `mpc85xx_smp_init()`, `qoriq_pm_ops`, MPIC/doorbell selection, `cpu-release-addr`.
- Risks/study notes: highly sensitive low-level code around cache flushes, spin tables, reset sequencing, and PM hooks; behavior diverges across PPC32/PPC64, SMT vs non-SMT, hotplug, kexec, and CoreNet vs legacy PM backends.
