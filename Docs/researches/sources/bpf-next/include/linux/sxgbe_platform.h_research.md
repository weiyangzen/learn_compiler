# Research: sources/bpf-next/include/linux/sxgbe_platform.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sxgbe_platform.h`
- Purpose: platform-data definitions for the Samsung Exynos 10G Ethernet controller driver.
- Important symbols/config: MDC clock selection constants, `sxgbe_mdio_bus_data`, `sxgbe_dma_cfg`, and `sxgbe_plat_data` with PHY addressing/interface, DMA tuning, PMT, and DMA mode preferences.
- Dependencies/integration: depends on PHY framework types; intended for legacy platform-data based board setup rather than DT-only discovery.
- Risks/study notes: fields are plain integers/pointers with little validation expressed here, so board code can easily supply inconsistent DMA/PHY configuration. This is configuration ABI between board/platform code and the driver.
