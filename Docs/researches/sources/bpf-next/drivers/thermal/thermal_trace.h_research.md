# Research: sources/bpf-next/drivers/thermal/thermal_trace.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_trace.h`
- Purpose: tracepoint definitions for thermal-zone temperature samples, trip events, and cooling-device updates, plus optional CPU/devfreq thermal power traces.
- Important symbols: `TRACE_EVENT(thermal_temperature)`, `TRACE_EVENT(cdev_update)`, `TRACE_EVENT(thermal_zone_trip)`, and optional `thermal_power_*` events.
- Dependencies: tracepoint infrastructure, public thermal types, `thermal_core.h`, optional CPU thermal/devfreq configs.
- Integration role: included with `CREATE_TRACE_POINTS` from `thermal_core.c`, giving the subsystem standardized ftrace/perf hooks for runtime inspection.
- Risks: trace payload fields mirror internal state; if structures or semantics change without updating traces, observability becomes misleading even if code still builds.
- Study notes: useful companion to `thermal_debugfs.c`: tracepoints capture event streams, while debugfs records accumulated histories.
