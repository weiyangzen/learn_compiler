# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra124-dfll-fcpu.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra124-dfll-fcpu.c`
- Purpose: platform driver that builds CPU OPP/CVB data for DFLL-controlled CPU clocks on Tegra114/124/210 and registers the DFLL device.
- Important symbols/configuration: `struct dfll_fcpu_data`, per-SoC `cpu_max_freq_table[]`, large `cvb_table` arrays/macros describing voltage-frequency curves and DFLL tuning (`tune0_low`, `tune0_high`, `tune1`, `tune_high_min_millivolts`), and OF match table `tegra124_dfll_fcpu_of_match`.
- Core behavior: `tegra124_dfll_fcpu_probe()` selects SoC data from DT match, reads CPU process/speedo info from `tegra_sku_info`, obtains regulator/PWM alignment, computes `soc->max_freq`, adds an OPP table with `tegra_cvb_add_opp_table()`, and registers DFLL control via `tegra_dfll_register()`.
- Dependencies/integration: depends on DFLL support (`clk-dfll.h`), CVB/OPP generation (`cvb.h`), regulator APIs, CPU device lookup, and SoC fuse-derived SKU info.
- Risks: failure paths are sensitive because OPP tables must be removed if DFLL registration fails; speedo IDs outside the table reject the device; correctness relies on large static data tables rather than executable logic.
- Study notes: most of the file is silicon characterization data. The probe/remove path is small; the substantive content is the encoded voltage/frequency policy per speedo/process bin.
