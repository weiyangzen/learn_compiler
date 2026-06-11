# Research: sources/bpf-next/arch/arm/mach-omap1/mmc.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/mmc.h`
Purpose: declares OMAP1 MMC geometry and the optional `omap1_init_mmc()` hook. Important symbols: controller counts, base addresses, `OMAP1_MMC_SIZE`, `omap1_init_mmc()`. Dependencies/integration: board code passes arrays of `struct omap_mmc_platform_data *`. Risks/study notes: header only; controller count differs by 15xx vs 16xx, so callers need correct `nr_controllers`.
