# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_3xxx_ipblock_data.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_3xxx_ipblock_data.c`
- Purpose: shared OMAP2/OMAP3 class definitions for common IP types rather than SoC instances.
- Important symbols: `omap2_uart_class`, `omap2_venc_hwmod_class`, base bus classes `l3_hwmod_class`, `l4_hwmod_class`, `mpu_hwmod_class`, `iva_hwmod_class`, and `omap2_hdq1w_class`.
- Dependencies: reset hook `omap_hdq1w_reset` from `hdq1w.h`, common sysconfig layouts from `omap_hwmod_common_data.h`, DMA headers included for surrounding platform context.
- Integration role: later SoC-specific files reuse these class objects when instantiating actual hwmods, avoiding duplicated `sysc` templates for UART/HDQ/base buses.
- Risks: these shared class objects are mutable at runtime through the hwmod core in some paths; if a later path duplicates or replaces a class pointer inconsistently, behavior may diverge across SoCs.
- Study notes: this file is short but structurally important because it separates “what kind of IP block this is” from “where this instance lives and how it is clocked.”
