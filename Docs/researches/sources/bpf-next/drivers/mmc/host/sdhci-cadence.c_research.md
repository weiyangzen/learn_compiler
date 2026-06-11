# Research: sources/bpf-next/drivers/mmc/host/sdhci-cadence.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-cadence.c`
- Purpose: Cadence SD/SDIO/eMMC host driver on top of `sdhci-pltfm`, with custom PHY programming, software tuning, enhanced-strobe control, and Pensando Elba byte-lane write handling.
- Important symbols/configuration: `struct sdhci_cdns_priv` stores HRS base, optional write-control register, reset line, PHY parameters, and enhanced-strobe state. PHY config comes from DT properties enumerated in `sdhci_cdns_phy_cfgs[]` and is applied via `sdhci_cdns_write_phy_reg()`/`sdhci_cdns_phy_init()`. Tuning is implemented in software by `sdhci_cdns_execute_tuning()` plus `sdhci_cdns_tune_blkgap()`. eMMC mode selection uses nonstandard HRS06 fields.
- Dependencies: SDHCI platform layer, OF, reset controller API, clock framework, MMC tuning helpers, and optional Elba-specific byte-enable semantics.
- Integration role: Adapts Cadence hardware, whose SDHCI slot registers live at `+0x200` and whose host/PHY controls live in separate HRS space. Probe enables v4 mode, reads/fakes capabilities, parses DT PHY tuning, and installs optional hardware-reset and enhanced-strobe callbacks.
- Risks: PHY programming and tuning depend on DT-provided values and hardware errata assumptions. The tuning algorithm picks the midpoint of the longest good streak across a limited 0..39 range; if the real valid range differs, robustness depends on those assumptions. Elba’s custom write path relies on strict locking around byte-lane control.
- Study notes: Distinguish HRS registers from the SDHCI-compatible SRS window. For SD, Cadence does not rely on standard hardware tuning; this driver reuses eMMC-like manual stepping.
