# Research: sources/bpf-next/arch/arm/kernel/smp_scu.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/smp_scu.c`
- Purpose: support for ARM SCU-based coherency and CPU power-state control on multi-core ARMv7 platforms.
- Important symbols/config: `scu_get_core_count()`, `scu_enable()`, `scu_power_mode()`, `scu_cpu_power_enable()`, `scu_get_cpu_power_mode()`, SCU register offsets.
- Dependencies: SCU MMIO base, CPU ID checks for errata/standby semantics, logical-to-hardware CPU mapping.
- Integration role: platform SMP code can use this to determine core count, enable coherency, and manage per-CPU standby/power state around low-power operations.
- Risks: only CPUs 0-3 are supported by the local power-mode accessor; erratum handling is Cortex-A9 specific; coherency changes require caches already flushed.
- Study notes: `scu_enable()` flushes all caches after enabling so CPU0’s pre-SCU writes become visible to other CPUs.
