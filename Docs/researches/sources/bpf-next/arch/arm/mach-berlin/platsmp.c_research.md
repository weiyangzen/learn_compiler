# Research: sources/bpf-next/arch/arm/mach-berlin/platsmp.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-berlin/platsmp.c`
- Purpose and role: Berlin SMP/hotplug using SCU enablement, vector-page patching, and per-CPU reset control.
- Key symbols/config: `berlin_smp_prepare_cpus()`, `berlin_boot_secondary()`, `berlin_perform_reset_cpu()`, optional hotplug hooks, and `CPU_METHOD_OF_DECLARE(... "marvell,berlin-smp" ...)`.
- Dependencies, risks, study notes: depends on mapping VECTORS_BASE and on `"marvell,berlin-cpu-ctrl"` DT node. Writing live exception vectors is delicate; verify the reset vector and `SW_RESET_ADDR` semantics together with `headsmp.S`.
