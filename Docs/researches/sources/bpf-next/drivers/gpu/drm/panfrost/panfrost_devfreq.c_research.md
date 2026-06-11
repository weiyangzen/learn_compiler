# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_devfreq.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_devfreq.c`
- Purpose: Devfreq/DVFS glue for Panfrost, tracking GPU busy/idle time and integrating OPP, regulator-backed frequency scaling, and thermal cooling.
- Important symbols/config: `panfrost_devfreq_update_utilization()` accumulates `busy_time`/`idle_time` guarded by a spinlock; `panfrost_devfreq_profile` polls every 50 ms using `simple_ondemand`; `panfrost_devfreq_init()` reads optional `speed-bin` NVMEM, installs OPP tables/regulators, captures `fast_rate`, sets governor thresholds, and registers cooling.
- Dependencies/integration/risks/study: tightly coupled with job submission via `record_busy/record_idle`; skips devfreq if more than one supply exists; risk: utilization math logs `busy / (total / 100)` and assumes nonzero total, though polling/reset sequencing likely makes divide-by-zero rare but worth auditing.
