# Research: sources/bpf-next/arch/arm/mach-omap2/pdata-quirks.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pdata-quirks.c`
Purpose: central legacy-platform-data compatibility layer for DT-based OMAP boot, including per-board quirks, auxdata injection, ti-sysc hooks, and a few pre-DT device setups. Important areas are board-specific init helpers (MMC biasing, USB hub GPIO resets, AM35xx EMAC reset/interrupt hooks, N900 quirks), `omap_auxdata_lookup[]`, `ti_sysc_pdata`, `ti_prm_pdata`, and the orchestration entry `pdata_quirks_init()`. Dependencies are broad: GPIO descriptor lookup, platform-device registration, TI sysc/prm platform_data, IOMMU/MMC/SmartReflex/audio pdata, clockdomain helpers, and DT compatibility matching. Risks: this is glue code with many compile-time conditionals and hard-coded physical addresses, so stale compat strings or auxdata entries can silently break legacy boards; notable bug surface is error handling around GPIO descriptors and side-effect ordering in board init.
