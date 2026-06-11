# Research: sources/bpf-next/drivers/firewire/core-trace.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core-trace.c`
- Purpose: owns FireWire tracepoint definitions and exports selected completion tracepoints for GPL consumers when tracepoints are enabled.
- Important symbols: `CREATE_TRACE_POINTS` before including `<trace/events/firewire.h>`; conditional `EXPORT_TRACEPOINT_SYMBOL_GPL()` for `isoc_inbound_single_completions`, `isoc_inbound_multiple_completions`, and `isoc_outbound_completions`.
- Dependencies: shared packet/PHY header definition headers and the generated trace event header.
- Integration role: centralizes tracepoint instantiation so all other core files can include the event declarations without multiple-definition issues.
- Risks: tiny file, but build correctness depends on exactly one translation unit defining `CREATE_TRACE_POINTS`.
- Study notes: tracepoint export is conditional on `TRACEPOINTS_ENABLED`, so consumers must tolerate builds without exported symbols.
