# Research: sources/bpf-next/tools/perf/util/tool.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tool.c`
Initializes the `perf_tool` callback table with defaults/stubs, provides the compressed-event handler when zstd is enabled, and builds a delegate wrapper that forwards every callback to another tool. Key symbols are `perf_tool__init()`, `perf_tool__compressed_is_stub()`, many `process_event_*_stub` handlers, and `delegate_tool__init()`. Dependencies include perf event/session abstractions, optional zstd support, and event pretty-printers for trace dumping; this file defines the dispatch behavior for nearly all event-processing frontends. Main risk is feature-flag sensitivity: compressed event support, ordered-events behavior, and stub defaults can silently change what a tool actually handles.
