# Research: sources/bpf-next/drivers/mmc/host/sdhci-xenon-phy.c

Source group: `group-002325-33f5fc7cc026`
Grouped report: `Docs/researches/groups/group-002325-33f5fc7cc026_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-xenon-phy.c`
- Purpose: Marvell Xenon PHY support, covering eMMC PHY 5.0/5.1 register abstractions, DT-configured PHY parameters, SoC pad-voltage control, PHY init, DLL/tuning preparation, and timing-mode-specific adjustment.
- Important symbols:
  - `struct xenon_emmc_phy_regs` abstracts per-PHY-version register offsets and magic values.
  - `struct xenon_emmc_phy_params` stores DT-tunable board parameters: slow mode, `znr`, `zpr`, tuning window parameters, pad-control info.
  - Main entrypoints: `xenon_phy_parse_params`, `xenon_phy_adj`, `xenon_soc_pad_ctrl`.
  - Core helpers: `xenon_emmc_phy_init`, `xenon_emmc_phy_enable_dll`, `xenon_emmc_phy_config_tuning`, `xenon_emmc_phy_set`, `xenon_hs_delay_adj`.
- Configuration and DT surface:
  - Reads `marvell,xenon-phy-type`, `marvell,xenon-phy-slow-mode`, `marvell,xenon-phy-znr`, `...-zpr`, `...-nr-success-tun`, `...-tun-step-divider`, and `marvell,pad-type`.
  - `get_dt_pad_ctrl_data()` also consumes the second MMIO resource (`of_address_to_resource(np, 1, ...)`) for SoC pad control on Armada 3700.
- Dependencies and integration:
  - Works through `struct xenon_priv` stored in `sdhci_pltfm_priv`; shares state with the main Xenon driver via `priv->phy_type`, `priv->clock`, `priv->timing`, `priv->bus_width`.
  - Invoked from `xenon_set_ios()` and voltage-switch logic in `sdhci-xenon.c`.
  - Depends on Xenon-specific registers/macros from `sdhci-xenon.h` plus generic SDHCI/MMC timing constants.
- Risks and sharp edges:
  - Contains many board-specific “magic” timings and impedance defaults; incorrect DT values can degrade signal integrity without obvious software failure.
  - PHY init and DLL lock are polling loops derived from clock rate; bad `host->clock` or unstable clocks directly affect timeout behavior.
  - DDR modes are explicitly under-handled: the code warns that fixed delay remains default and timing issues may occur.
  - SoC pad control support is narrow; only Armada 3700 gets custom pad-voltage behavior here.
- Study notes:
  - The file’s structure is version abstraction first, runtime adjustment second. Compare `xenon_emmc_5_0_phy_regs` vs `xenon_emmc_5_1_phy_regs`, then follow `xenon_phy_adj()`.
  - `xenon_emmc_phy_set()` is the main policy function; it branches on timing mode, SDIO vs non-SDIO, slow-mode bypass, DLL/strobe behavior, and pull-up/down programming.
