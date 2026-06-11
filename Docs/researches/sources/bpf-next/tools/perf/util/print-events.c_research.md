# Research: sources/bpf-next/tools/perf/util/print-events.c

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/print-events.c`
Implements `perf list`-style event/metric output by combining PMU events, raw PMU descriptors, SDT events, metrics, and libpfm events. Important flows are `print_events()`, SDT enumeration via build-id/probe cache, metric grouping via RB-tree (`struct mep`), and `is_event_supported()` which probes kernel support by trying to open an `evsel`. Dependencies span PMU registry, metrics tables, probe cache, build-id cache, tracepoints, libpfm, and thread maps. Integration role: this is the presentation layer over PMU/metric discovery, and `is_event_supported()` is also used by PMU deprecation checks. Visible risk: the `print_sdt_events()` call site appears to pass `deprecated`/`scale_unit` in swapped argument positions relative to `print_callbacks::print_event`, so this file deserves careful ABI/signature checking.
