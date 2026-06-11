# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-k1.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-k1.c`
Purpose: SDHCI platform driver for SpacemiT K1/K3 controllers, with custom PHY/DLL handling and HS200/HS400 eMMC support.

Important symbols/configuration:
- Registers are concentrated in a small vendor block: MMC control, TX config, PHY control/function, DLL config/status, and pad config.
- `struct spacemit_sdhci_host` stores enabled `core` and `io` clocks; `pltfm_host->clk` is set to the IO clock.
- Helper bitops (`spacemit_sdhci_setbits/clrbits/clrsetbits`) keep vendor-register updates readable and preserve unrelated bits.
- `spacemit_sdhci_reset()` re-enables PHY and pad settings after full reset and marks MMC-card mode when MMC is present.
- HS400 support is split across `spacemit_sdhci_pre_select_hs400`, `spacemit_sdhci_post_select_hs400`, `spacemit_sdhci_pre_hs400_to_hs200`, and `spacemit_sdhci_hs400_enhanced_strobe`, all backed by `spacemit_sdhci_phy_dll_init()`.

Dependencies/integration:
- Uses common SDHCI platform code plus clock/reset frameworks and `mmc_of_parse()`.
- Probe conditionally installs MMC host callbacks only when MMC support is present (`!MMC_CAP2_NO_MMC`), then fetches clocks/resets and adds the host.

Risks:
- The DLL lock polling timeout is only 100us; marginal silicon or clock instability will warn and possibly run degraded.
- `set_uhs_signaling()` only sets HS200/HS400 bits and does not explicitly clear old mode bits; correctness depends on reset/downgrade paths.
- Probe error handling is minimal; the platform init path assumes `sdhci_pltfm_init()` failures are the main early-stop cases.

Study notes:
- The key design is “generic SDHCI core + vendor sideband state machine”.
- Read reset, UHS signaling, and HS400 transition helpers together; they form a coherent PHY mode sequence.
