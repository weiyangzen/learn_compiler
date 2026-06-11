# Research: sources/bpf-next/drivers/mmc/host/sdhci_am654.c

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci_am654.c`
- Purpose: TI AM654/J721E/AM62-family SDHCI platform driver adding PHY/DLL tuning, regmap-backed sideband register control, CQHCI integration, SoC/revision quirks, runtime PM, and device-tree property handling.
- Important symbols: `struct sdhci_am654_data` stores PHY tap delays, DLL controls, flags, and quirks; `td[]` maps MMC timing modes to DT property names; `sdhci_am654_set_clock()` and `sdhci_j721e_4bit_set_clock()` program OTAP/ITAP/DLL behavior; `sdhci_am654_platform_execute_tuning()` performs platform-specific ITAP sweep tuning.
- Configuration: SoC variation is encoded by `struct sdhci_am654_driver_data` and `of_match`/`soc_device_match()` tables. DT properties like `ti,otap-del-sel-*`, `ti,itap-del-sel-*`, `ti,trm-icp`, `ti,driver-strength-ohm`, `ti,strobe-sel`, `ti,clkbuf-sel`, and `ti,fails-without-test-cd` directly affect PHY programming and advertised capabilities.
- Dependencies: `sdhci.c` core, `sdhci-pltfm`, `cqhci`, regmap, clocks, runtime PM, SoC revision matching, and MMC DT parsing. CQE is attached through `sdhci_am654_cqe_add_host()`.
- Integration role: this driver keeps generic request/interrupt logic in the core but overrides clocking, reset, voltage switching, IRQ preprocessing for CQE, and tuning. It also disables or descope features such as HS400 on certain silicon revisions.
- Risks: tuning logic depends on empirical pass/fail windows over 32 ITAP values and retries up to `RETRY_TUNING_MAX`; missing DT tap values can silently strip mode capabilities. Runtime resume must restore sideband PHY/slot registers before handing back to the core. The custom `write_b` power-on polling is timing-sensitive.
- Study notes: follow the probe flow: `sdhci_pltfm_init()` -> regmap init -> DT parse -> `mmc_of_parse()` -> runtime PM/clock enable -> `sdhci_am654_init()`. The main differentiation from generic SDHCI is the PHY programming model, not the request engine.
