# Research: sources/bpf-next/drivers/mmc/host/sdhci-xenon.c

Source group: `group-002325-33f5fc7cc026`
Grouped report: `Docs/researches/groups/group-002325-33f5fc7cc026_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-xenon.c`
- Purpose: Platform driver for Marvell Xenon SDHC, combining generic SDHCI with Xenon-specific clocking, slot enablement, auto-clock-gating, PHY coordination, voltage switching, runtime/system PM, and DT/ACPI probing.
- Important symbols:
  - `xenon_reset`/`xenon_reset_exit` restore Xenon-specific registers after `SDHCI_RESET_ALL`.
  - `xenon_set_ios` disables preset-value usage for problematic eMMC modes, calls generic `sdhci_set_ios`, then re-applies PHY adjustments.
  - `xenon_start_signal_voltage_switch` manually keeps internal clock alive and applies SoC pad control before/around standard voltage switch.
  - Probe-time orchestration: `xenon_probe_params`, `xenon_sdhc_prepare`, `xenon_replace_mmc_host_ops`, `xenon_probe`.
- Configuration and DT/ACPI surface:
  - Matches OF compatibles for `armada-ap806/ap807/cp110/3700` and `ac5`; ACPI IDs cover AP806/AP807/CP110.
  - Reads `marvell,xenon-sdhc-id` and `marvell,xenon-tun-count`, then delegates PHY-property parsing to `xenon_phy_parse_params()`.
- Dependencies and integration:
  - Uses `sdhci-pltfm`, Xenon PHY helper file, MMC core, runtime PM, clocks (`core`, optional `axi`), ACPI/OF, DMA mask APIs.
  - Replaces several `mmc_host_ops` to interpose Xenon-specific behavior: `set_ios`, `start_signal_voltage_switch`, `init_card`, `execute_tuning`, `enable_sdio_irq`.
  - PM flow coordinates `sdhci_runtime_suspend_host`/`resume_host` with Xenon slot re-prepare and PHY state invalidation.
- Risks and sharp edges:
  - Several hardware workarounds are implicit policy: retuning forced to mode 1, preset registers suppressed for HS/eMMC modes, `MMC_CAP_BUS_WIDTH_TEST` cleared, SDCLK-off-while-idle toggled based on frequency.
  - AC5 over-2GB RAM handling deliberately breaks ADMA/64-bit DMA to rely on bounce buffering, then later widens the DMA mask to 34 bits; this is subtle and easy to regress.
  - Runtime suspend resets `priv->clock` to force PHY re-adjustment; missing that dependency would cause post-resume command errors.
  - Voltage switching depends on pad-control side effects and special handling when `vqmmc` is absent.
- Study notes:
  - Read probe/setup first, then `xenon_set_ios()` and PM hooks. Much of the controller behavior is driven by `struct xenon_priv`.
  - The driver mostly delegates signal-quality logic to `sdhci-xenon-phy.c`; this file is about platform lifecycle and controller policy.
