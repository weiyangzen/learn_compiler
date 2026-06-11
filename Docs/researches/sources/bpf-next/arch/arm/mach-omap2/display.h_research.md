# Research: sources/bpf-next/arch/arm/mach-omap2/display.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/display.h`
- Purpose: small integration header for DSS helper registration and DISPC device attributes.
- Important symbols: `struct omap_dss_dispc_dev_attr`, `omap_init_vrfb()`, `omap_init_fb()`, `omap_init_vout()`.
- Integration role: shared contract between display integration code and feature-specific helper implementations.
- Study notes: `manager_count` and `has_framedonetv_irq` directly drive reset sequencing in `display.c`.
