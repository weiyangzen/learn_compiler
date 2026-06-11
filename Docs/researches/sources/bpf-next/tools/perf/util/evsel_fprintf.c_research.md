# Research: sources/bpf-next/tools/perf/util/evsel_fprintf.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evsel_fprintf.c`
- Purpose: formatting helpers for printing event selectors and symbol/callchain sample locations.
- Important symbols/config:
  - `evsel__fprintf()` prints grouped events, verbose attr dumps, freq/period summaries, and tracepoint field names.
  - `sample__fprintf_callchain()` renders callchain cursor nodes with optional IP, symbol, DSO, offsets, srcline, and stop-list truncation.
  - `sample__fprintf_sym()` prints either a callchain or a single symbolized location.
- Dependencies: `evlist`, `evsel`, `perf_event_attr__fprintf`, callchain cursor APIs, symbol/map/dso/srcline helpers, optional libtraceevent.
- Integration role: shared presentation layer for `perf evlist`, report-like views, and diagnostics.
- Risks:
  - Output behavior depends heavily on bitflag combinations; missing cursor/map/symbol cases must remain graceful.
  - Deferred callchain cookie rendering is specialized and easy to regress.
- Study notes:
  - The formatting code is mostly presentation, but it reveals expected invariants for callchain cursor population and `evsel__tp_format()` availability.
