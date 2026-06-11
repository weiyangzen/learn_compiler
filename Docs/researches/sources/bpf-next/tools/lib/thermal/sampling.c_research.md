# Research: sources/bpf-next/tools/lib/thermal/sampling.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/sampling.c`
Purpose: sampling-path netlink client for temperature sample notifications. Important symbols: `handle_thermal_sample()`, `thermal_sampling_handle()`, `thermal_sampling_fd()`, `thermal_sampling_init/exit`. Dependencies/integration: depends on `thermal_nl` and `struct thermal_ops.sampling.tz_temp`; this is the streaming counterpart to event and command channels. Risks/study notes: sample dispatch directly calls `th->ops->sampling.tz_temp` without a null check, so initialization should ensure a valid callback before enabling sampling.
