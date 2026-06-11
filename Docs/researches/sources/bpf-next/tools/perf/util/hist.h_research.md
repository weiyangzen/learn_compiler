# Research: sources/bpf-next/tools/perf/util/hist.h

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hist.h`
- Purpose: data model and public API for the histogram/reporting subsystem.
- Important symbols/config: defines `struct hists`, `struct hist_entry`, `struct he_stat`, filter/column enums, iterator interfaces, HPP formatting types, hierarchy navigation helpers, and inline accessors like `evsel__hists()` and `hist_entry__get_percent_limit()`.
- Dependencies/integration: this header is the contract between sample processing, sorting/display code, callchain code, TUI/browser code, and HPP formatter registration.
- Risks/study notes: `struct hist_entry` is large and ownership-heavy; many members are optional and their validity depends on report mode. The zero-length `callchain[0]` tail and unioned hierarchy/callchain fields are layout-sensitive and explain why allocation is customized in `hist.c`.
