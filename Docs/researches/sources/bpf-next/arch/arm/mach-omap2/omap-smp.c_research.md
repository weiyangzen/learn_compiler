# Research: sources/bpf-next/arch/arm/mach-omap2/omap-smp.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-smp.c`
- Purpose: SMP operations for OMAP4/4460/5/DRA7: CPU enumeration, prepare, secondary init, and wakeup.
- Important symbols: `struct omap_smp_config`, SoC-specific `*_cfg`, `omap4_smp_prepare_cpus()`, `omap4_boot_secondary()`, `omap4_secondary_init()`, `omap4_smp_ops`.
- Dependencies: wakeupgen/AuxCoreBoot registers, SCU, GIC helpers, secure monitor APIs, powerdomain/clockdomain APIs, startup stubs from `omap-headsmp.S`.
- Integration role: architecture `smp_operations` provider that bridges generic ARM SMP boot to OMAP ROM and PM quirks.
- Risks: boot path depends on whether CPU1 is already parked, old startup addresses, secure-vs-GP release bits, and multiple errata workarounds; `cfg` is partially built across init phases.
- Study notes: `omap4_smp_maybe_reset_cpu1()` is a kexec/suspend robustness guard that validates preserved startup addresses.
