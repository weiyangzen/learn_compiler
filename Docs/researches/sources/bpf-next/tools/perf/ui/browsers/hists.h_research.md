# Research: sources/bpf-next/tools/perf/ui/browsers/hists.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/hists.h`
Purpose: public declaration of the histogram browser object used by the TUI browser code.

Important symbols/configuration: `struct hist_browser` embeds `struct ui_browser` plus current selection pointers, timer/env/filter state, row-count caches, and a title callback. Public entry points are `hist_browser__new`, `hist_browser__delete`, `hist_browser__run`, `hist_browser__init`.

Dependencies/integration: ties UI-layer code to `hists`, `hist_entry`, `map_symbol`, `perf_env`, `pstack`, and optional block-event context.

Risks: most fields are mutable runtime state rather than opaque internals, so callers can couple to implementation details.

Study notes: this header is small, but understanding each cached count field (`nr_non_filtered_entries`, `nr_hierarchy_entries`, `nr_callchain_rows`) is useful before reading `hists.c`.
