# Research: sources/bpf-next/tools/perf/util/evsel_fprintf.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evsel_fprintf.h`
- Purpose: declarations and print-option flags for `evsel_fprintf.c`.
- Important symbols/config:
  - `struct perf_attr_details` controls event-group, verbose, freq, and trace-field printing.
  - `EVSEL__PRINT_*` flags define orthogonal symbol/callchain rendering options.
  - Exposes `perf_event_attr__fprintf()` callback shape.
- Dependencies: standard I/O types plus forward declarations for perf symbolization types.
- Integration role: lightweight API boundary for callers formatting events or sample locations.
- Risks:
  - Flag interactions are not validated here; callers must compose meaningful combinations.
- Study notes:
  - Read alongside `sample__fprintf_callchain()` to understand which flags affect indentation versus payload.
