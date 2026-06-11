# Research: sources/bpf-next/arch/arm/mach-zynq/platsmp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/platsmp.c`
- Purpose: Zynq SMP bring-up and optional hotplug using an SLCR-controlled stop/start mechanism and a low-memory trampoline.
- Important symbols: `ncores`; `zynq_cpun_start()` stops a CPU, optionally writes trampoline code to address 0, flushes caches, then starts it via SLCR; `zynq_smp_init_cpus()`, `zynq_smp_prepare_cpus()`, `zynq_secondary_init()`, and optional `zynq_cpu_die()`/`zynq_cpu_kill()`.
- Dependencies/integration: depends on `zynq_scu_base`, SLCR helpers, the assembly trampoline, and generic ARM secondary entry `secondary_startup_arm`.
- Risks/study notes: address validation in `zynq_cpun_start()` is subtle; low-memory access differs depending on whether `PAGE_OFFSET` is physically 0; hotplug is effectively WFI-based because no true power control is shown.
