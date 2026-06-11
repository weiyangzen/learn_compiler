# Research: sources/bpf-next/tools/perf/ui/gtk/progress.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/progress.c`
Purpose: GTK backend for the generic UI progress interface.

Important symbols/configuration: static `dialog`/`progress`, `gtk_ui_progress__update`, `gtk_ui_progress__finish`, and `gtk_ui_progress__init`. It lazily creates a small progress window and updates a fraction/text label.

Dependencies/integration: assigns `ui_progress__ops` for GTK mode.

Risks: singleton globals; manual `gtk_main_iteration()` assumes no main loop is running yet.

Study notes: very small adapter over `ui/progress.*`.
