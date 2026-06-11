# Research: sources/bpf-next/drivers/cpufreq/sti-cpufreq.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/sti-cpufreq.c`
Purpose: STMicroelectronics helper driver that selects the correct OPP subset for cpufreq-dt based on SoC major/minor version, process code, and substrate bits read from syscon/regmap. Important symbols: global `ddata`, `sti_cpufreq_fetch_major()`, `sti_cpufreq_fetch_minor()`, `sti_cpufreq_fetch_regmap_field()`, `sti_cpufreq_set_opp_info()`, and `sti_cpufreq_init()`; compat filtering is limited to `stih407/410/418`. Integration/risk: it does not implement a cpufreq driver itself, but configures OPP matching via `dev_pm_opp_set_config()` and then always registers `cpufreq-dt`; missing DT properties or unreadable syscon values fall back to `DEFAULT_VERSION`, which can widen OPP eligibility. Study note: this is a good example of a “pre-cpufreq-dt OPP selector” rather than a direct frequency-switching driver.
