# Research: sources/bpf-next/tools/perf/ui/gtk/browser.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/browser.c`
Purpose: GTK utility helpers shared by the browser front-end.

Important symbols/configuration: `perf_gtk__signal`, `perf_gtk__resize_window`, `perf_gtk__get_percent_color`, optional `perf_gtk__setup_info_bar`, and `perf_gtk__setup_statusbar`.

Dependencies/integration: depends on GTK widgets/screen geometry and shared `pgctx` fields.

Risks: signal handler calls UI teardown paths; resizing uses monitor geometry from the current GDK window.

Study notes: color thresholds come from `MIN_RED`/`MIN_GREEN` elsewhere; this file is basic GTK scaffolding.
