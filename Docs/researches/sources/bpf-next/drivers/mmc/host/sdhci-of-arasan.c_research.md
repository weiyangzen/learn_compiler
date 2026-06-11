# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-arasan.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-arasan.c`
- Purpose: feature-rich Arasan SDHCI driver supporting many SoC integrations, optional CQE, external/internal PHY handling, syscon-backed capability programming, Xilinx/ZynqMP/Versal tap-delay control, and clock-provider exposure to PHY consumers.
- Important symbols/configuration: `struct sdhci_arasan_data` holds host, clocks, PHY state, CQE flag, clock-provider state, optional syscon map, and quirks. `sdhci_arasan_soc_ctl_map` abstracts SoC-specific writable capability fields (`baseclkfreq`, `clockmultiplier`, `support64b`). `sdhci_arasan_of_match` maps compatibles to `sdhci_arasan_of_data` bundles of quirks, pdata, clock ops, and syscon layout.
- Dependencies: SDHCI/CQHCI, CCF clock provider API, syscon/regmap, generic PHY, reset, Xilinx firmware PM APIs (`zynqmp_pm_*`), MMC DT phase parsing.
- Integration role: probe configures clocks, optional syscon, capability fields, optional exported clocks, DT phase tables, MMC properties, optional dynamic ZynqMP firmware config, optional Arasan PHY/CQE path for `arasan,sdhci-5.1`, then adds the host either through plain SDHCI or CQE setup. Suspend/resume manages host, PHY, and clocks.
- Risks: highly platform-specific branching with many side effects outside the host block: syscon writes, firmware PM calls, clock-provider registration, and PHY power state. Error handling must keep these in sync. `of_clk_add_provider()` is called twice via `sdhci_arasan_register_sdcardclk()` and `...sampleclk()` on the same node, which is non-obvious and worth validating against expected DT provider semantics. Voltage switch handling for `arasan,sdhci-5.1` intentionally lies to the core for 1.8V, which is a compatibility workaround that can surprise maintainers.
- Study notes: separate the file mentally into four areas: core SDHCI ops, CQE support, clock/tap-delay provider machinery, and SoC-specific probe-time customization. ZynqMP/Versal timing is driven by phase tables and custom `clk_ops.set_phase`, not by generic SDHCI tuning alone.
