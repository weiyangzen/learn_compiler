# Research: sources/bpf-next/arch/arm/mach-omap2/voltage.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/voltage.c`
Purpose: top-level voltage-domain registry and common helpers for reading/resetting/scaling voltages, looking up tables, attaching PMIC info, and late init of VC/VP. Important symbols are `voltdm_list`, `voltdm_scale()`, `omap_voltage_late_init()`, `voltdm_lookup()`, and `voltdm_init()`. Integration role: central orchestrator that wires SoC-specific voltage-domain objects to clock-derived timing, VC init, and VP init. Risks/study: late init overwrites `voltdm->scale` with VC then VP if both exist, so effective scaling path depends on field presence/order; table lookup rounds target voltages upward to the next declared OPP entry.
