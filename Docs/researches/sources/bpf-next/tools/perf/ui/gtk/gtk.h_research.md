# Research: sources/bpf-next/tools/perf/ui/gtk/gtk.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/gtk.h`
Purpose: GTK frontend interface and shared context definition.

Important symbols/configuration: `struct perf_gtk_context` stores main window/notebook plus optional info bar and status bar; declares lifecycle (`perf_gtk__init`, `perf_gtk__exit`, activate/deactivate context), helpline/progress/HPP init, and GTK histogram/annotation entry points.

Dependencies/integration: central header for all GTK UI files; conditionally supports `HAVE_GTK_INFO_BAR_SUPPORT`.

Risks: global `pgctx` makes the GTK frontend effectively singleton state.

Study notes: good map of the GTK surface area.
