# Research: sources/bpf-next/drivers/bcma/Kconfig

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/Kconfig`
- Purpose: BCMA bus-driver configuration matrix.
- Important symbols/config: top-level `BCMA`, host backends (`BCMA_HOST_PCI`, `BCMA_HOST_SOC`), optional core drivers (`BCMA_DRIVER_PCI`, `BCMA_DRIVER_MIPS`, `BCMA_DRIVER_GMAC_CMN`, `BCMA_DRIVER_GPIO`), flash helpers (`BCMA_PFLASH`, `BCMA_SFLASH`, `BCMA_NFLASH`), debug flag.
- Dependencies: PCI, MIPS, GPIOLIB, `HAS_IOMEM`, `HAS_DMA`, `PCI_DRIVERS_LEGACY`, `OF` indirectly through code.
- Integration role: selects which BCMA bus environments and per-core support code build.
- Risks/study notes: several symbols default `y`, so enabling `BCMA` pulls in substantial support automatically; some options are only valid built-in (`BCMA_DRIVER_PCI_HOSTMODE` depends on `BCMA = y`).
