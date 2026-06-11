# Research: sources/bpf-next/drivers/mmc/host/sdhci-esdhc-mcf.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-esdhc-mcf.c`
- Purpose: ColdFire-family Freescale eSDHC driver for big-endian hardware with custom clock divider logic, endian-swapped data handling, and platform-data-based card/bus configuration.
- Important symbols/configuration: `struct pltfm_mcf_data` stores three clocks plus bus-width/shadow state. Big-endian accessors (`esdhc_mcf_read*/write*`) reinterpret SDHCI register layout and preserve host-control semantics. `esdhc_mcf_pltfm_set_clock()` derives divisors from ColdFire PLL registers and programs SDCLKFS/DVS manually. DMA read data is byte-swapped post-transfer in `esdhc_mcf_request_done()`, and write bounce buffers are pre-swapped in `esdhc_mcf_copy_to_bounce_buffer()`.
- Dependencies: SDHCI platform layer, generic Freescale eSDHC register definitions, platform data `struct mcf_esdhc_platform_data`, and clock framework.
- Integration role: Adapts an eSDHC-derived but big-endian ColdFire controller to the generic SDHCI stack, with required software data-endian correction and mandatory platform-data configuration.
- Risks: Depends on external platform data rather than DT/ACPI, so misconfigured `cd_type`/`max_bus_width` will directly misstate host behavior. The data-path byte swapping is essential for DMA correctness; missing it would corrupt transfers silently.
- Study notes: The big-endian accessor layer and bounce-buffer/data-swap path are the main items to understand. This driver intentionally disables CMD23 via quirk because the controller times out on large cards otherwise.
