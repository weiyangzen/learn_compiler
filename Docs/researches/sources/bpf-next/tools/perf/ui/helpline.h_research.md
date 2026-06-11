# Research: sources/bpf-next/tools/perf/ui/helpline.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/helpline.h`
Purpose: public helpline abstraction.

Important symbols/configuration: `struct ui_helpline` with `pop/push/show` hooks; externs for `helpline_fns`, `ui_helpline__current`, and `ui_helpline__last_msg`; wrapper function declarations.

Dependencies/integration: shared by generic UI code and TUI/GTK implementations.

Risks: header exposes globals directly.

Study notes: pair with `ui/helpline.c` and backend files.
