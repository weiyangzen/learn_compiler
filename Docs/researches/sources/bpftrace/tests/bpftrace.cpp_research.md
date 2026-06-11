# Research: sources/bpftrace/tests/bpftrace.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/bpftrace.cpp`
- Purpose: broad integration tests for `BPFtrace` probe registration, timestamp handling, module discovery, key sorting, and map formatting.
- Key symbols: `parse_probe()` builds a long pass pipeline from parse through compile; helper checkers validate `Probe` fields for kprobe/uprobe/usdt/tracepoint/profile/etc.; later tests cover `sort_by_key`, `resolve_timestamp`, `list_modules`, and `format()`/`output.map()` for scalar, aggregate, histogram, and tseries maps.
- Integration/risk/study notes: this file touches many runtime seams: probe expansion, naming, BTF-backed probe forms, map aggregation semantics, stable sort behavior, and text output conventions. Because many expectations are exact strings, small formatting changes or mock map-layout assumptions will break tests aggressively.
