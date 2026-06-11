# Research: sources/bpf-next/drivers/spi/spi-pxa2xx-platform.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-pxa2xx-platform.c`
- Purpose: platform/ACPI/OF glue layer for the common PXA2xx SPI core, including SSP discovery and synthetic platform-data creation when board data is absent.
- Important symbols/configuration: `pxa2xx_spi_init_pdata()` is the main constructor for `struct pxa2xx_spi_controller`. It derives `ssp_type` from an already-enumerated SSP, device match data, or `intel,spi-pxa2xx-type` property; sets DMA defaults; reads `num-cs` and `spi-slave`; and optionally enables iDMA64 via a `"lpss_priv"` resource.
- SSP acquisition: legacy platforms may use `pxa_ssp_request()`/`pxa_ssp_free()` via `pxa2xx_spi_ssp_request()`. Otherwise `pxa2xx_spi_init_ssp()` maps MMIO, acquires clock/IRQ, fills `ssp_device`, and tries to derive `port_id` from ACPI UID.
- Probe/remove flow: probe ensures platform info exists, chooses an `ssp_device`, enables runtime PM/autosuspend, then calls `pxa2xx_spi_probe()`. Remove synchronizes PM, calls `pxa2xx_spi_remove()`, and disables PM.
- Integration role: bridges firmware descriptions (`acpi_device_id`, `of_device_id`) and older PXA SSP infrastructure to the generic core implementation.
- Risks/study notes: the file supports multiple enumeration models, so reading it together with `spi-pxa2xx.c` is necessary. `enable_dma` defaults to true in synthetic pdata, so actual DMA availability is resolved later by the core.
