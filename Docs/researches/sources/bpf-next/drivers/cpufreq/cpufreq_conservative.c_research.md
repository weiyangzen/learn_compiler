# Research: sources/bpf-next/drivers/cpufreq/cpufreq_conservative.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_conservative.c`
- Purpose: demand-based “conservative” governor that changes frequency gradually in steps instead of jumping aggressively.
- Important symbols: `struct cs_policy_dbs_info`, `struct cs_dbs_tuners`, `cs_dbs_update()`, tunables `down_threshold`, `freq_step`, `sampling_down_factor`, `ignore_nice_load`.
- Control logic: reuses common DBS load accounting via `dbs_update()`. Increases requested frequency by one computed step when load exceeds `up_threshold`; decreases only after `sampling_down_factor` intervals and only if load drops below `down_threshold`.
- Dependencies: `cpufreq_governor.h`/common DBS engine, `__cpufreq_driver_target()`, governor sysfs attribute helpers/macros.
- Integration role: instantiates `struct dbs_governor cs_governor` with conservative-specific alloc/init/start/limits methods and common DBS wrapper callbacks. Can also provide `cpufreq_default_governor()` under Kconfig.
- Risks: `requested_freq` is governor-local state and must be reset on limit changes (`cs_limits()`) to avoid stale targets. `freq_step == 0` intentionally disables active scaling, which is easy to misread as misconfiguration.
- Study notes: compare with ondemand to see how both share the DBS framework but differ only in target computation and tunables.
