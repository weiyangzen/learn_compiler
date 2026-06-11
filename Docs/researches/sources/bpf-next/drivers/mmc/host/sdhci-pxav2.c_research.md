# Research: sources/bpf-next/drivers/mmc/host/sdhci-pxav2.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pxav2.c`
- Purpose: Marvell PXA v1/v2 SDHCI platform glue with platform-data/DT parsing, clock-gating/reset quirks, SDIO errata workaround, and variant-specific ops.
- Important symbols/configuration: `struct sdhci_pxav2_host` holds saved SDIO request and optional pinctrl states; `pxav2_reset()` reapplies clock-delay and clock-gating policy after full reset; `pxav1_request_done()` issues a dummy CMD0 using GPIO-repurposed CMD pin as an SDIO silicon workaround; `pxav2_variant`/`pxav1_variant` choose ops and quirks by compatible string.
- Dependencies/integration: uses `sdhci_pltfm_init()`, PXA platform data (`pxa_sdhci.h`), optional DT-derived `sdhci_pxa_platdata`, and common PM ops from `sdhci_pltfm_pmops`; registered as platform driver `"sdhci-pxav2"`.
- Risks: the SDIO workaround intentionally delays request completion until a fabricated CMD0 interrupt arrives, so IRQ/pinctrl interactions are subtle; probe enables clocks via managed helpers and returns directly on errors, so lifetime assumptions are important.
- Study notes: separate pxav1-only SDIO behavior from pxav2 generic behavior; the `variant` table is the real dispatch point.
