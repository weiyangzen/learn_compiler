# Research: sources/bpf-next/drivers/mmc/host/uniphier-sd.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/uniphier-sd.c`
- Purpose: Socionext UniPhier SD/eMMC wrapper around the TMIO core, adding UniPhier-specific clocks/resets, voltage/UHS switching, syscon-backed mode control, and either internal or external DMA engines.
- Important symbols/config: `struct uniphier_sd_priv`, capability flags `UNIPHIER_SD_CAP_EXTENDED_IP` / `UNIPHIER_SD_CAP_BROKEN_DMA_RX`, two `tmio_mmc_dma_ops` implementations, `uniphier_sd_set_clock()`, `uniphier_sd_start_signal_voltage_switch()`, and `uniphier_sd_probe()`.
- Dependencies/integration: directly reuses `tmio_mmc_host_alloc()` / `tmio_mmc_host_probe()` from the TMIO core; also depends on DMAEngine, pinctrl, regmap/syscon, reset controls, clocks, and DT match data to select IP generation/quirks.
- Risks/study notes: internal DMA is deliberately restrictive (`max_segs = 1`, 8-byte alignment, RX disabled on broken variants); external DMA request failure falls back to PIO even for `-EPROBE_DEFER`; UHS support is optional and is disabled at probe if pinctrl/syscon setup fails.
