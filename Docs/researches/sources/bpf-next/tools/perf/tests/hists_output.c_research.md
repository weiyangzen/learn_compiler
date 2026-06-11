# Research: sources/bpf-next/tools/perf/tests/hists_output.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/hists_output.c`
- Purpose: exercises histogram output ordering for different combinations of `field_order` and `sort_order`.
- Key symbols: five testcases mutate global `field_order`/`sort_order`, load the same synthetic samples, then inspect the RB-tree order and merged periods using macros like `COMM`, `DSO`, `SYM`, `CPU`, `PID`.
- Dependencies/integration: covers `setup_sorting`, `hists__collapse_resort`, and `evsel__output_resort`; relies on the fake machine fixture and a single `cpu-clock` evsel.
- Risks/study notes: these tests are tightly coupled to perf’s current sort-key semantics and field deduplication behavior, e.g. duplicate `dso` fields and output without an overhead column.
