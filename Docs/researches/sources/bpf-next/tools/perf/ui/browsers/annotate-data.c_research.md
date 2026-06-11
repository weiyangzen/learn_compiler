# Research: sources/bpf-next/tools/perf/ui/browsers/annotate-data.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/annotate-data.c`
Implements a tree-style TUI browser for annotated data types, building a nested `browser_entry` hierarchy from `annotated_member` children, aggregating per-event histogram data, and supporting fold/unfold operations with visible-entry counts. Integration spans `annotate-data`, `evsel` group iteration, and the generic browser API; notable risks are memory-management complexity in the custom child lists, ignored top-level `add_child_entries()` failure in `collect_entries()`, and a likely bug where the “Samples” column prints a local `nr_samples = 0` instead of histogram data.
