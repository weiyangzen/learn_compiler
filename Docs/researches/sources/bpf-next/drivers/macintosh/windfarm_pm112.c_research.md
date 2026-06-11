# Research: sources/bpf-next/drivers/macintosh/windfarm_pm112.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pm112.c`
- Purpose: thermal control logic for `PowerMac11,2` (dual-core desktop G5), combining per-core CPU loops with backside, slots, and drive-bay loops.
- Key symbols: `create_cpu_loop()` pulls PID/FVT data from SMU SAT partitions, `cpu_fans_tick()`, `cpu_check_overtemp()`, `pm112_tick()`, and notifier handlers that bind controls/sensors by Windfarm name.
- Dependencies/integration: depends on `windfarm_smu_*`, `windfarm_lm75_sensor`, `windfarm_max6690_sensor`, `windfarm_cpufreq_clamp`, and exported `smu_sat_get_sdb_partition()`. It is a `platform_driver` bound to the core `"windfarm"` device.
- Risks: `cpu_thist` is not prefilled on first use, so average overtemp starts from zeros and ramps in over time. `pm112_remove()` unregisters the notifier but never releases refs acquired by `wf_get_control()/wf_get_sensor()`. Overtemp thresholds are duplicated in macros, including a repeated `HIGH_OVER_IMMEDIATE` define.
