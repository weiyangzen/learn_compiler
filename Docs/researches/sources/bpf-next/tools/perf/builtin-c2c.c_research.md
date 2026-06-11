# Research: sources/bpf-next/tools/perf/builtin-c2c.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-c2c.c`
- Purpose: implements `perf c2c record/report`, including memory-event recording setup and an extensive cacheline-sharing analysis/reporting pipeline.
- Important symbols/config: global `struct perf_c2c c2c`; custom histogram entry `struct c2c_hist_entry` embeds `struct hist_entry` plus c2c stats, CPU/node bitmaps, per-node stats, and nested per-cacheline hists; `process_sample_event()` resolves callchains and memory info, decodes c2c stats, aggregates at both global-cacheline and per-cacheline levels; large `c2c_dimension`/`c2c_fmt` system defines sortable/renderable report columns; `perf_c2c__report()` sets display/coalesce policies, processes session events, resorts hists, and renders stdio or TUI.
- Dependencies: wide perf analysis stack including mem-events, mem-info, mem2node, hist/sort/ui/browser/annotation subsystems, callchain support, NUMA topology from perf env, optional SLang UI.
- Integration role: specialized analysis command for cache-to-cache contention and false sharing, plus a recorder that constructs the right `perf record` argv for memory events.
- Risks: very stateful global configuration; many behaviors pivot on architecture, build flags, and recorded sample types; memory ownership is complex due to nested hist structures and custom alloc/free ops; several custom sort/output strings are composed dynamically and any unsupported token becomes runtime failure.
- Study notes: this file is effectively its own reporting framework layered on perf’s hists APIs; the `dimensions[]` table and `hpp_list__parse()` are the key entry points for understanding report layout composition.
