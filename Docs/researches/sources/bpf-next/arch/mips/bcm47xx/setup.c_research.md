# Research: sources/bpf-next/arch/mips/bcm47xx/setup.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/setup.c`
Purpose: core BCM47xx runtime setup covering bus registration, restart/halt behavior, board detection, machine name, CPU wait workaround, and final bus/board device registration. Important symbols: exported `bcm47xx_bus`/`bcm47xx_bus_type`, `plat_mem_setup()`, `bcm47xx_bus_setup()`, `bcm47xx_register_bus_complete()`. Dependencies: SSB/BCMA host APIs, NVRAM/SPROM helpers, watchdog control, device core. Integration: the central BCM47xx bootstrap hub. Risks/study notes: early `plat_mem_setup()` must avoid allocators, so full BCMA init is deferred; restart/halt semantics are bus-specific; BCMA path allocates a synthetic SoC `struct device` for DMA constraints.
