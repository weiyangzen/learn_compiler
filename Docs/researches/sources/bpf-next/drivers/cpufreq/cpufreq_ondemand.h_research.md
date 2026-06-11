# Research: sources/bpf-next/drivers/cpufreq/cpufreq_ondemand.h

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_ondemand.h`
- Purpose: ondemand-specific DBS extensions and x86-specific default `io_is_busy` policy.
- Important symbols: `struct od_policy_dbs_info`, `struct od_dbs_tuners`, `to_dbs_info()`, `od_should_io_be_busy()`.
- Dependencies: common DBS header; on x86, `<asm/cpu_device_id.h>` and `boot_cpu_data`.
- Integration role: supplements the generic DBS structures used by `cpufreq_ondemand.c` with phase-tracking and powersave-bias state.
- Risks: `sample_type` is a bitfield flag controlling two-step bias operation; incorrect resets would skew switching cadence.
- Study notes: the `od_should_io_be_busy()` heuristic is architecture-specific policy baked into the governor default, not cpufreq core behavior.
