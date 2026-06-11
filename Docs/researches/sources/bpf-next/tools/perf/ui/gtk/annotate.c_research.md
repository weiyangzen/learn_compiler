# Research: sources/bpf-next/tools/perf/ui/gtk/annotate.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/annotate.c`
Purpose: GTK annotation viewer that displays disassembly/source lines for a symbol with overhead percentages.

Important symbols/configuration: column enum `ANN_COL__*`, helpers `perf_gtk__get_percent`, `perf_gtk__get_offset`, `perf_gtk__get_line`, and top-level `hist_entry__gtk_annotate`/`perf_gtk__show_annotations`. It supports event groups by concatenating per-member percentages.

Dependencies/integration: depends on annotation/disassembly infrastructure (`symbol__annotate`, `symbol__calc_percent`, `annotated_source__hist_entry`), GTK widgets (`GtkListStore`, `GtkTreeView`, notebook tabs), and the shared GTK context `pgctx`.

Risks: after populating the view it frees `notes->src->source` lines in place, so ownership assumptions matter; string buffers are fixed-size; GTK code assumes legacy GTK2 APIs.

Study notes: this is UI-only; the actual disassembly generation happens in util/annotation code elsewhere.
