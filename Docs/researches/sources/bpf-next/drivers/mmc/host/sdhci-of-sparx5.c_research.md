# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-sparx5.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-sparx5.c`
Purpose: Microchip Sparx5 SDHCI OF driver for a DW-based controller, adding syscon-controlled clock delay/cacheability tuning and eMMC-specific sideband control.

Important symbols/configuration:
- `struct sdhci_sparx5_data` stores the host pointer, CPU syscon regmap, and configured clock delay.
- CPU syscon registers control `MSHC_DLY_CC` delay and ACP cache attributes; host-side vendor register `MSHC2_EMMC_CTRL` controls eMMC reset and eMMC-mode tagging.
- `sdhci_sparx5_adma_write_desc()` implements the same 128MB boundary split workaround seen in other DWC-based drivers.
- `sdhci_sparx5_set_emmc()` and `sdhci_sparx5_reset_emmc()` keep `CARD_IS_EMMC` and RST_N behavior correct for non-removable media.
- Pdata forces `SDHCI_QUIRK2_HOST_NO_CMD23` and `SDHCI_QUIRK2_NO_1_8_V`.

Dependencies/integration:
- Uses `sdhci-pltfm`, clock framework, OF parsing, `syscon_regmap_lookup_by_compatible()`, and optional DT property `microchip,clock-delay`.
- Probe sets delay through syscon, performs eMMC hardware reset for non-removable cards, suppresses SD/SDIO caps for eMMC, then registers the host.

Risks:
- `delay_clock` defaults are weakly initialized; only valid DT values are applied, otherwise behavior depends on zeroed allocation state.
- Cacheability handling is conditional on DMA mode and `CONFIG_DMA_DECLARE_COHERENT`; DMA behavior may differ noticeably across builds.
- Non-removable detection gates eMMC-specific behavior, so incorrect removable metadata would misconfigure reset and capability masking.

Study notes:
- This is a good example of a small glue layer around a DWC/SDHCI core.
- The meaningful logic is mostly outside SDHCI registers, in system-controller sideband configuration.
