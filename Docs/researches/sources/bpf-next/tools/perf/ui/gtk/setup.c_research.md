# Research: sources/bpf-next/tools/perf/ui/gtk/setup.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/gtk/setup.c`
Purpose: initialize and tear down the GTK frontend.

Important symbols/configuration: `perf_gtk__init()` registers GTK error ops, helpline, progress, HPP color handlers, then calls `gtk_init_check`; `perf_gtk__exit()` unregisters and quits GTK main loop.

Dependencies/integration: used via dynamic loading from `ui/setup.c`.

Risks: partial init ordering matters; `perf_gtk__exit()` is a no-op if no active context exists.

Study notes: this is the single entry point resolved by `dlsym`.
