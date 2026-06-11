# Research: sources/bpf-next/arch/arm/mach-spear/spear320.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-spear/spear320.c`
- Purpose: SPEAr320 machine description that binds DT-compatible boards to shared SPEAr3xx setup, DMA channel tables, AMBA auxdata, and extra static MMIO mapping.
- Important symbols: `spear320_dma_info` enumerates PL08x slave channel names/signals; `spear320_ssp_data` and `spear320_uart_data` attach DMA parameters to PL022/PL011 instances; `spear320_auxdata_lookup` injects platform data into DT-created devices.
- Dependencies/integration: mutates shared `pl080_plat_data` from `spear3xx.c`, uses `pl08x_filter_id`, shared `pl022_plat_data`, `spear3xx_map_io()`, `spear3xx_timer_init()`, and registers the machine via `DT_MACHINE_START`.
- Risks/study notes: platform data is global and patched at boot, so ordering matters; DMA channel names must match consumers exactly; `spear320_map_io()` depends on the extra `VA_SPEAR320_SOC_CONFIG_BASE` mapping existing before common clock/timer setup.
