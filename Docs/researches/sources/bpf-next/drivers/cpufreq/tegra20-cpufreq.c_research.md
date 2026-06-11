# Research: sources/bpf-next/drivers/cpufreq/tegra20-cpufreq.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/tegra20-cpufreq.c`
Purpose: Tegra20/30-era helper that computes `supported_hw` bitmasks from fuse-derived process/speedo IDs and then launches `cpufreq-dt`. Important symbols: `cpu0_node_has_opp_v2_prop()`, `tegra20_cpufreq_probe()`, and the devm cleanup helpers wrapping `dev_pm_opp_put_supported_hw()` and `platform_device_unregister()`. Integration/risk: relies on `tegra_sku_info`, OPP-v2 DT presence, and `dev_pm_opp_set_supported_hw()` semantics; it refuses legacy tables and only works if the DT is modern enough. Study note: compared with TI/ST/Allwinner helpers, this one is the simplest “derive version mask then hand off to cpufreq-dt” pattern.
