# Research: sources/bpf-next/drivers/cpufreq/cpufreq_ondemand.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_ondemand.c`
- Purpose: ondemand governor, a more aggressive DBS governor that ramps quickly to max or proportional load-based frequency.
- Important symbols: `generic_powersave_bias_target()`, `dbs_freq_increase()`, `od_update()`, `od_dbs_update()`, tunables `up_threshold`, `sampling_down_factor`, `ignore_nice_load`, `io_is_busy`, `powersave_bias`.
- Control logic: if load exceeds threshold, jump toward max and optionally stretch sampling interval via `rate_mult`; otherwise compute proportional `freq_next` between `cpuinfo.min_freq` and `cpuinfo.max_freq`. Optional `powersave_bias` alternates between high/low frequencies to approximate an average lower target.
- Dependencies: shared DBS core, `cpufreq_ondemand.h`, frequency tables for biasing, `tick_nohz_is_active()` to choose threshold defaults, external bias override hooks via `od_register_powersave_bias_handler()`.
- Integration role: packaged as `od_dbs_gov`; can be the default governor by Kconfig and offers exported hooks for arch/platform-specific powersave-bias behavior.
- Risks: bias mode introduces two-phase sampling (`OD_NORMAL_SAMPLE` / `OD_SUB_SAMPLE`) and delayed low-frequency follow-up, which is easy to break. Shared tunable updates intentionally take per-policy `update_mutex` to avoid inconsistent `rate_mult`.
- Study notes: unlike conservative, ondemand’s main heuristic is “go fast on high load, otherwise scale proportionally,” with optional frequency averaging through `freq_hi/freq_lo`.
