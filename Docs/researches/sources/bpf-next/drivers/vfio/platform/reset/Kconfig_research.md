# Research: sources/bpf-next/drivers/vfio/platform/reset/Kconfig

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/reset/Kconfig`
Purpose: config menu for platform-specific reset helpers, all explicitly marked deprecated. Important symbols are `VFIO_PLATFORM_CALXEDAXGMAC_RESET`, `VFIO_PLATFORM_AMDXGBE_RESET`, and `VFIO_PLATFORM_BCMFLEXRM_RESET`; the whole file is wrapped in `if VFIO_PLATFORM`, so these helpers are for the generic platform driver rather than AMBA. Study note: `BCMFLEXRM` defaults on `ARCH_BCM_IPROC`, while the others are opt-in only.
