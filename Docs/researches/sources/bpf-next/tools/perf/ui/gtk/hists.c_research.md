# Research: sources/bpf-next/tools/perf/ui/gtk/hists.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/hists.c`
Purpose: GTK histogram browser rendering for standard and hierarchy views, including callchains.

Important symbols/configuration: GTK-specific HPP color callbacks via `perf_gtk__init_hpp`; callchain population helpers for flat/folded/graph modes; `perf_gtk__show_hists`, `perf_gtk__show_hierarchy`, and `evlist__gtk_browse_hists`.

Dependencies/integration: depends on `hists`/`hist_entry`, `callchain_param`, `symbol_conf`, `perf_hpp` format lists, GTK tree views/tree stores, and shared GTK context setup.

Risks: `MAX_COLUMNS` is fixed at 32; folded callchain construction uses repeated `asprintf`/free loops; symbol column detection is heuristic (“use last column for now”); hierarchy header composition duplicates logic from TUI/stdio paths.

Study notes: this is the GTK analogue of `browsers/hists.c` but without the same deep interactive state machine.
