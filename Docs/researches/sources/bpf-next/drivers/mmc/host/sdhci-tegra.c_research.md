# Research: sources/bpf-next/drivers/mmc/host/sdhci-tegra.c

Source group: `group-002325-33f5fc7cc026`
Grouped report: `Docs/researches/groups/group-002325-33f5fc7cc026_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-tegra.c`
- Purpose: Tegra-specific SDHCI platform driver layering NVIDIA vendor register programming, SoC quirks, pad calibration, voltage/pinctrl handling, CQHCI integration, runtime PM, and probe/remove logic on top of generic `sdhci`/`sdhci-pltfm`.
- Important symbols:
  - `struct sdhci_tegra_soc_data` selects per-SoC `pdata`, DMA mask, quirk bits, and tap-delay bounds.
  - `struct sdhci_tegra` holds runtime state: pinctrl states, pad autocal offsets, tap/trim defaults, tuned tap, CQE enable, TMCLK, stream ID, calibration timestamps.
  - Quirk bits (`NVQUIRK_*`) gate most behavior: spec version overrides, UHS mode exposure, pad calibration/control, CQE quirks, TMCLK support, stream ID programming.
  - Core hooks: `tegra_sdhci_reset`, `tegra_sdhci_set_clock`, `tegra_sdhci_set_uhs_signaling`, `tegra_sdhci_execute_tuning`, `sdhci_tegra_probe`, `sdhci_tegra_add_host`.
- Configuration and DT surface:
  - Reads `supports-cqe`, `nvidia,default-tap`, `nvidia,default-trim`, `nvidia,dqs-trim`.
  - Reads many autocal properties such as `nvidia,pad-autocal-pull-up-offset-3v3`, `...-1v8`, `...-sdr104`, `...-hs400`, plus `...-timeout` variants.
  - Compatible table maps `nvidia,tegra20/30/114/124/210/186/194/234-sdhci` to static quirk tables.
- Dependencies and integration:
  - Depends on generic `sdhci`, `sdhci-pltfm`, `cqhci`, MMC core, regulators, pinctrl, resets, OPP/clk/pm-runtime, Tegra IOMMU stream ID helper.
  - CQE support is opt-in via DT; `sdhci_tegra_cqhci_ops` works around Tegra’s inability to write block size while CQE is enabled/unhalted.
  - Probe path wires custom `mmc_host_ops` for request-time recalibration, voltage switching, HS400 enhanced strobe, and HW tuning fallback.
- Risks and sharp edges:
  - Heavily errata-driven: command/transfer write shadowing, interrupt masking, card-clock disable around tap changes/tuning, and infinite busy-wait mode for long R1B operations.
  - Calibration/tuning logic is timing-sensitive and SoC-dependent; bad DT defaults or missing pinctrl states can silently force weaker fallback drive strengths.
  - `tegra_sdhci_request()` recalibrates every 100 ms, adding latency and coupling request path to pad-calibration health.
  - Stream ID fallback to `0x7f` on lookup failure may be platform-fragile.
- Study notes:
  - The main architectural pattern is “generic SDHCI plus vendor-register state machine.” Read `tegra_sdhci_reset()`, `tegra_sdhci_set_uhs_signaling()`, and `tegra_sdhci_pad_autocalib()` together.
  - Tuning has two paths: manual `platform_execute_tuning` search for older SoCs and post-processed HW tuning for newer ones.
  - Static SoC tables are effectively the ABI for platform behavior; comparing `soc_data_tegra210/186/234` shows feature evolution.
