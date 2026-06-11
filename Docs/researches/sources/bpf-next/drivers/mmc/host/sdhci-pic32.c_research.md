# Research: sources/bpf-next/drivers/mmc/host/sdhci-pic32.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pic32.c`
- Purpose: platform SDHCI driver for Microchip PIC32 SoCs using the common `sdhci-pltfm` helper plus PIC32-specific bus-width and shared-bus handling.
- Important symbols/configuration: `struct pic32_sdhci_priv` stores `sys_clk`/`base_clk`; `pic32_sdhci_set_bus_width()` applies an erratum workaround by forcing `SDHCI_CTRL_CDSSEL`; `pic32_sdhci_get_ro()` always reports writable because WP is unstable; `pic32_sdhci_shared_bus()` selects first shared clock/IRQ pins when slot type indicates shared bus.
- Dependencies/integration: uses `sdhci_pltfm_init()`, `sdhci_add_host()`, `mmc_of_parse()`, clocks, optional platform DMA setup hook, and OF match `"microchip,pic32mzda-sdhci"`; registers a standalone platform driver.
- Risks: probe error paths do not call `sdhci_pltfm_remove()`/free host explicitly, relying on managed resources and core cleanup conventions; hardware behavior is partly inferred from caps bits and errata-specific control-bit forcing.
- Study notes: compare with `sdhci-pltfm.c` to see what the helper provides versus what PIC32 overrides locally.
