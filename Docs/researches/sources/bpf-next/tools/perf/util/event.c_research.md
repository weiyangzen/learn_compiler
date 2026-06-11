# Research: sources/bpf-next/tools/perf/util/event.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/event.c`
Core perf-event formatting and processing helpers: `perf_event__name`, many `perf_event__fprintf_*` printers, thin `perf_event__process_*` wrappers into `machine__process_*`, kallsyms symbol-start lookups, schedstat printers, and address-to-map/symbol resolution through `thread__find_map*`, `thread__find_symbol*`, and `machine__resolve`.  
Integration/risk: this file sits on the hot path between raw `union perf_event` records and higher-level machine/thread/symbol state, with heavy dependence on globals like `perf_host`, `perf_guest`, and `symbol_conf`; the code is robustly layered, but incorrect cpumode/sample metadata or missing maps turn quickly into filtered or unresolved samples.
