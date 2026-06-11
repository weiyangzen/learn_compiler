# Research: sources/bpf-next/tools/perf/ui/hist.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/hist.c`
Purpose: core histogram formatting/printing library shared by TUI/GTK/stdio paths. It defines HPP formatters, sort logic, column widths, hierarchy header handling, and stdio histogram dumping with callchains.

Important symbols/configuration: `hpp__fmt`, `hpp__fmt_acc`, `hpp__fmt_mem_stat`, `perf_hpp__format[]`, `perf_hpp_list`, `perf_hpp__init`, `hists__sort_list_width`, `hists__fprintf`, `events_stats__fprintf`, plus many macro-generated color/entry/sort handlers. Behavior is driven by `symbol_conf.*`, `field_order`, `sort_order`, `perf_guest`, and `callchain_param`.

Dependencies/integration: sits between `hist_entry`/`hists` data and UI consumers; used by TUI/GTK HPP init code, stdio dumping, hierarchy formatting, and column-width reset paths.

Risks: many macro-generated functions hide control flow; format/width logic depends on global config and event-group pairing; hierarchy HPP duplication allocates cloned formats; callchain printing has multiple modes and print limits.

Study notes: this is the most important non-UI file in the subset. Start with `perf_hpp__format[]`, then `perf_hpp__init()`, then `hists__fprintf()`.
