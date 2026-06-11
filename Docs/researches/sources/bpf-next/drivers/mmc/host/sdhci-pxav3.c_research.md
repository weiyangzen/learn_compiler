# Research: sources/bpf-next/drivers/mmc/host/sdhci-pxav3.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pxav3.c`
- Purpose: Marvell PXA v3 / Armada 38x SDHCI driver with runtime PM, MBUS window programming, errata-specific UHS signaling updates, and optional pinctrl switching for high-speed modes.
- Important symbols/configuration: `struct sdhci_pxa` stores IO/core clocks, pinctrl states, and optional `sdio3_conf_reg`; `mv_conf_mbus_windows()` programs DRAM windows for DMA reachability; `armada_38x_quirks()` patches capability bits and optional SDIO3 config mapping; `pxav3_gen_init_74_clocks()`, `pxav3_set_uhs_signaling()`, and `pxav3_set_power()` provide notable non-default host behavior.
- Dependencies/integration: built on `sdhci-pltfm`, `pxa_sdhci.h`, OF matching for `"mrvl,pxav3-mmc"` and `"marvell,armada-380-sdhci"`, plus runtime PM and MBUS APIs.
- Risks: capability bits are deliberately overridden due to errata, so register dumps alone may mislead; clock/pinctrl switching is tied to requested frequency and UHS mode; runtime PM must stay synchronized with host/core clock enables.
- Study notes: Armada-specific quirks are layered on top of generic pxav3 behavior, so follow probe order carefully: helper init, clock enable, errata patching, OF parse, pinctrl, runtime PM, add_host.
