# Research: sources/bpf-next/arch/arm/mach-alpine/platsmp.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-alpine/platsmp.c`
Alpine SMP operations. `alpine_boot_secondary()` computes `__pa_symbol(secondary_startup)`, rejects addresses above 32 bits, and delegates to `alpine_cpu_wakeup(cpu_logical_map(cpu), addr)`; `alpine_smp_prepare_cpus()` just initializes CPU PM support. Integration is via `CPU_METHOD_OF_DECLARE("al,alpine-smp")`; main risk is the explicit 32-bit physical resume-address limitation.
