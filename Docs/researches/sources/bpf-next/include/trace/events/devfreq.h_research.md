# Research: sources/bpf-next/include/trace/events/devfreq.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/devfreq.h`
- Purpose: tracepoints for devfreq frequency changes and monitor polling snapshots.
- Important symbols/configuration: `devfreq_frequency` logs old/new frequency and computes a percentage load from `busy_time/total_time`; `devfreq_monitor` records current frequency, polling interval, and the same derived load.
- Dependencies: `linux/devfreq.h`, `linux/tracepoint.h`.
- Integration role: provides a simple performance/power telemetry surface for devfreq governors and device drivers.
- Risks: load is derived and saturates to `0` when `total_time == 0`; no raw governor name or decision reason is captured.
- Study notes: both events lean on `dev_name(&devfreq->dev)` as the primary identity, which is typical for device-oriented tracing.
