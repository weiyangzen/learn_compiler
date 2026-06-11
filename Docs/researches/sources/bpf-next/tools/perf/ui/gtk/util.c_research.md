# Research: sources/bpf-next/tools/perf/ui/gtk/util.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/util.c`
Purpose: GTK context management and GTK-specific error/warning implementations.

Important symbols/configuration: global `pgctx`; `perf_gtk__activate_context`, `perf_gtk__deactivate_context`, `perf_gtk__error`, info-bar or statusbar warning backends, and exported `perf_gtk_eops`.

Dependencies/integration: hooks into generic `perf_error__register` from `ui/util.c`; uses GTK dialogs/info bar/statusbar.

Risks: `perf_gtk__activate_context()` only initializes `main_window`, leaving other fields to be filled later; error/warning fall back to `stderr` if GTK context/allocation is unavailable.

Study notes: useful for seeing how nonfatal UI messaging is abstracted per frontend.
