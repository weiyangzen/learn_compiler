# Research: sources/bpf-next/tools/perf/tests/hists_filter.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hists_filter.c`
- Purpose: checks histogram filtering by thread, DSO, symbol name, socket, and combined filters while preserving base statistics.
- Key symbols: `fake_samples` adds a `socket` field; `add_hist_entries()` inserts identical synthetic samples into every evsel in an `evlist`; `test__hists_filter()` repeatedly applies `hists__filter_by_*` routines and validates both invariant totals and filtered totals.
- Dependencies/integration: covers `hists__collapse_resort`, `evsel__output_resort`, and the per-filter non-filtered counters on `struct hists`; uses two parsed events (`cpu-clock`, `task-clock`) to ensure behavior is per-evsel.
- Risks/study notes: the test assumes the fourth sample is collapsed into an existing `main` entry, so entry counts differ from sample counts by design; cleanup only drops maps, not thread refs, because threads remain owned by machine teardown.
