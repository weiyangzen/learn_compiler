# Research: sources/bpf-next/drivers/soc/samsung/exynos-asv.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-asv.c`
Purpose: Adaptive Supply Voltage support that adjusts CPU OPP voltages based on chip binning/fuse information.

Important symbols/configuration: `exynos_asv_init()` reads product ID from ChipID regmap, selects a SoC-specific probe function (`exynos5422_asv_init` only in this visible subset), waits for CPU0 OPPs to exist, optionally reads `samsung,asv-bin`, initializes subsystem back-pointers, and then updates OPPs. `exynos_asv_update_cpu_opps()` matches CPU DT compatibles to `asv->subsys[]`, finds exact OPPs by frequency, computes new voltage via `opp_get_voltage()`, and calls `dev_pm_opp_adjust_voltage()`. `exynos_asv_update_opps()` deduplicates by shared `opp_table` and refreshes the energy model with `em_dev_update_chip_binning()`.

Dependencies/integration: Depends on OPP core, energy model, CPU device discovery, and SoC-specific ASV data from `exynos5422-asv.*`.

Risks/study notes: Only visible SoC support is Exynos5800/5422-class. Exact-frequency OPP matching means DT OPP tables must align with ASV tables. Voltage updates are in-place, so later consumers see binned voltages transparently.
