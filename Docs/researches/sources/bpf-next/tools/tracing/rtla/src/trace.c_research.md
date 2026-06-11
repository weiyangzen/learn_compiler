# Research: sources/bpf-next/tools/tracing/rtla/src/trace.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/trace.c`
- Purpose: wraps tracefs/TEP instance lifecycle, trace saving, event registration, filter/trigger management, and missed-event accounting for rtla tools.
- Important symbols/config: instance management via `trace_instance_init/start/stop/destroy`; event list management via `trace_event_alloc()`, `trace_event_add_filter()`, `trace_event_add_trigger()`, `trace_events_enable()/disable()/destroy()`; `save_trace_to_file()` copies the trace file to userspace output; hist triggers get special post-stop capture through `trace_event_save_hist()`.
- Dependencies/integration: built on `tracefs` and `libtraceevent` (`tep_*`, `trace_seq`); `collect_registered_events()` calls per-event handlers previously installed by tools like timerlat hist/top; uses `utils.h` helpers for logging, allocation, prefixes, and path sizing.
- Risks/study notes: filter/trigger enablement is all-or-fail and does not roll back already-enabled earlier events; `collect_registered_events()` ignores handler return values; hist saving assumes trigger strings beginning with `"hist:"` and writes `<system>_<event>_hist.txt` in CWD.
