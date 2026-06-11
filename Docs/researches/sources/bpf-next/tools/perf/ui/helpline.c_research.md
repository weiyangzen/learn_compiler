# Research: sources/bpf-next/tools/perf/ui/helpline.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/helpline.c`
Purpose: frontend-agnostic helpline dispatcher with no-op defaults.

Important symbols/configuration: global `ui_helpline__current`, default `struct ui_helpline`, `helpline_fns`, and wrappers `ui_helpline__pop/push/fpush/puts/printf/vshow`.

Dependencies/integration: GTK and TUI backends replace `helpline_fns` at init time.

Risks: `ui_helpline__vpush()` passes the same `va_list` to `vasprintf` and fallback `vfprintf`, which is generally unsafe after consumption unless copied.

Study notes: this is a classic strategy table; backend selection happens elsewhere.
