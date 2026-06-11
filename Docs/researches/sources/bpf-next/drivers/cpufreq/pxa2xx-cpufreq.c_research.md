# Research: sources/bpf-next/drivers/cpufreq/pxa2xx-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/pxa2xx-cpufreq.c`
- Purpose: cpufreq driver for Intel/Marvell PXA25x/PXA27x, with static frequency/voltage tables and optional regulator support. Key tables are `pxa255_run_freqs`, `pxa255_turbo_freqs`, and `pxa27x_freqs`; module params `pxa255_turbo_table` and `pxa27x_maxfreq` shape policy.
- Mechanisms: `find_freq_tables()` selects the active table by CPU type and turbo mode, `pxa_set_target()` adjusts `vcc_core` before/after `clk_set_rate()` depending on direction, and init synthesizes cpufreq tables from the static arrays before registering a standard driver with `driver_data = &pxa_cpufreq_data`.
- Risks/study notes: frequency/voltage coordination is best-effort; the code explicitly suppresses errors on voltage reduction after a successful clock change. Table generation is simple, but policy correctness depends on accurate CPU-type detection and `pxa27x_maxfreq` tuning.
