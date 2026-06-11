# Research: sources/bpf-next/include/linux/devfreq_cooling.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/devfreq_cooling.h`
- Purpose: glue between devfreq-managed devices and the thermal cooling framework.
- Important symbols/config: `struct devfreq_cooling_power` with optional `get_real_power`; registration helpers `of_devfreq_cooling_register_power`, `of_devfreq_cooling_register`, `devfreq_cooling_register`, `devfreq_cooling_em_register`, `devfreq_cooling_unregister`.
- Dependencies/integration: depends on `devfreq`, `thermal`, and optionally energy-model style power estimation.
- Risks/study notes: if `get_real_power` is absent, the framework falls back to precomputed tables scaled by utilization from `devfreq->last_status`, so stats quality directly affects thermal decisions. All registration helpers degrade to `ERR_PTR(-EINVAL)` when `CONFIG_DEVFREQ_THERMAL` is off.
