# Research: sources/bpf-next/arch/arm/mach-ux500/platsmp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-ux500/platsmp.c`
- Purpose: Ux500 SMP bring-up using backup RAM mailboxes and SCU enablement.
- Important symbols: `UX500_CPU1_JUMPADDR_OFFSET` and `UX500_CPU1_WAKEMAGIC_OFFSET`; `ux500_smp_prepare_cpus()` maps backup RAM and SCU, enables SCU, and marks CPUs possible; `ux500_boot_secondary()` writes `secondary_startup` and a magic wake value, then sends an IPI.
- Dependencies/integration: exposed via `CPU_METHOD_OF_DECLARE(..., "ste,dbx500-smp", ...)`.
- Risks/study notes: implementation is tailored to ROM behavior waiting on backup RAM magic; only hotplug action shown is `wfi()` in `ux500_cpu_die()`.
