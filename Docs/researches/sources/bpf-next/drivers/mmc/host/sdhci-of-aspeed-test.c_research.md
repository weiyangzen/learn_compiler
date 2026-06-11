# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-aspeed-test.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-aspeed-test.c`
- Purpose: KUnit coverage for `aspeed_sdhci_phase_to_tap()` conversion logic.
- Important symbols/configuration: `aspeed_sdhci_phase_ddr52` checks 52 MHz mapping and inversion boundary around 180 degrees; `aspeed_sdhci_phase_hs200` checks 200 MHz mapping and saturation; suite name is `sdhci-of-aspeed`.
- Dependencies: KUnit plus access to `aspeed_sdhci_phase_to_tap()` and `ASPEED_SDHCI_TAP_PARAM_INVERT_CLK` from the including driver.
- Integration role: compiled by textual inclusion from `sdhci-of-aspeed.c` when `CONFIG_MMC_SDHCI_OF_ASPEED_TEST` is enabled.
- Risks: only validates phase-to-tap arithmetic, not register programming, slot capability mirroring, divider selection, or DT phase parsing.
- Study notes: boundary expectations document the intended quantization and inversion behavior better than comments in the driver itself.
