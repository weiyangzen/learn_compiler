# Research: sources/bpf-next/drivers/cpufreq/sun50i-cpufreq-nvmem.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/sun50i-cpufreq-nvmem.c`
Purpose: Allwinner helper that reads SoC efuse bins from nvmem, translates them into an OPP “speedX” property and optional `supported_hw` mask, then instantiates `cpufreq-dt`. Important symbols: `sunxi_cpufreq_data`, per-SoC `*_efuse_xlate()` functions, `dt_has_supported_hw()`, `sun50i_cpufreq_get_efuse()`, and `sun50i_cpufreq_nvmem_probe()`. Integration/risk: depends on DT OPP descriptor compatibles, nvmem cells, optional ARM SMCCC revision data for H616, and stores per-CPU OPP config tokens for cleanup; unknown bins intentionally degrade to conservative defaults, but malformed DT/nvmem wiring blocks bring-up. Study note: this file shows both property-name based OPP selection (`speedN`) and `opp-supported-hw` selection in the same driver.
