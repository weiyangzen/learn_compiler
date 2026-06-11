# Research: sources/bpf-next/include/trace/events/hw_pressure.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/hw_pressure.h`
- Purpose: single tracepoint for per-CPU hardware pressure updates, likely tied to scheduler thermal/capacity pressure accounting.
- Important symbols: `hw_pressure_update(cpu, hw_pressure)` records CPU id plus unsigned long pressure value.
- Dependencies/integration: minimal dependency on `linux/tracepoint.h`; system name is `hw_pressure` but include guard uses `_TRACE_THERMAL_PRESSURE_H`, reflecting close relation to thermal-pressure plumbing. Risk/study note: semantics of `hw_pressure` are external to this header.
