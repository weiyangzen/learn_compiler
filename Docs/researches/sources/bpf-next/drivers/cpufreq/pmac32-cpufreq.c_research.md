# Research: sources/bpf-next/drivers/cpufreq/pmac32-cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/pmac32-cpufreq.c`
- Purpose: PowerMac 32-bit cpufreq driver supporting several Apple laptop/desktop mechanisms: PMU-controlled switching, GPIO slewing, 7447A DFS, and 750FX PLL control.
- Important symbols: `low_freq`/`hi_freq`/`cur_freq`, function pointers `set_speed_proc` and `get_speed_proc`, `pmac_cpu_freqs[]`, and the multiple backend setters such as `pmu_set_cpu_speed()`, `gpios_set_cpu_speed()`, `dfs_set_cpu_speed()`, `cpu_750fx_cpu_speed()`.
- Key logic: machine/CPU detection in `pmac_cpufreq_setup()` selects one backend and derives low/high frequencies from OF properties or runtime GPIO state. `pmac_cpufreq_target()` delegates to `do_set_cpu_speed()`, which also handles L3 cache quirks.
- Dependencies/configuration: extensive PowerPC/PowerMac platform hooks (`pmac_call_feature`, PMU, GPIOs, OF properties, low-level assembly helpers, cache SPRs, MPIC); driver is marked `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` by default except some 7447A setups.
- Integration role: broad compatibility layer for older Apple hardware with two-state frequency control and custom suspend/resume handling.
- Risks: many board-specific heuristics and hard-coded machine checks; some transitions manipulate interrupts, caches, PMU, and sleep state directly; comments acknowledge the implementation is messy and should be split by hardware type.
- Study notes: first identify which backend a given machine uses via `pmac_cpufreq_setup()`. Then read only that backend’s setter/getter path; otherwise the file is easy to over-read.
