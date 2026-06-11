# Research: sources/bpf-next/drivers/mmc/host/sdhci-pltfm.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pltfm.c`
- Purpose: generic helper layer for platform SDHCI drivers: init, add/remove host, property parsing, default ops, and shared suspend/resume helpers.
- Important symbols/configuration: `sdhci_pltfm_clk_get_max_clock()`, default `sdhci_pltfm_ops`, `sdhci_get_property()` for firmware/device-property quirks, `sdhci_pltfm_init()` for resource mapping plus host allocation, and `sdhci_pltfm_suspend()/resume()` for clock-gated PM.
- Dependencies/integration: used by many platform glue drivers through `sdhci_pltfm_init*`; depends on generic property APIs and, conditionally, legacy PPC machine detection for WP inversion compatibility.
- Risks: property parsing mutates quirks directly, so board DT properties materially alter host semantics; `clock-frequency` is stored in `pltfm_host->clock` but this file does not enforce its use, leaving behavior to child drivers.
- Study notes: this is the baseline to read before any platform-specific `sdhci-*.c`; it explains the common host/private layout and default callback set.
