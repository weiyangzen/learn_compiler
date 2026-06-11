# Research: sources/bpf-next/tools/perf/ui/gtk/helpline.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/helpline.c`
Purpose: GTK implementation of the helpline/status messaging backend.

Important symbols/configuration: `gtk_helpline_pop`, `gtk_helpline_push`, `gtk_helpline_show`, and `perf_gtk__init_helpline()`. `gtk_helpline_show` accumulates partial messages until newline, then pushes only the first line.

Dependencies/integration: plugs into generic `helpline_fns` from `ui/helpline.*` and writes to GTK statusbar widgets in `pgctx`.

Risks: static `backlog` and shared global buffer mean non-reentrant behavior.

Study notes: mirrors the TUI helpline abstraction but with GTK statusbar semantics.
