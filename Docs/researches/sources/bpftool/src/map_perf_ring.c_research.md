# Research: sources/bpftool/src/map_perf_ring.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/map_perf_ring.c`
- Purpose: Backs `bpftool map event_pipe`, streaming events from a `BPF_MAP_TYPE_PERF_EVENT_ARRAY`.
- Important symbols/configuration: `MMAP_PAGE_CNT`, `struct event_pipe_ctx`, `print_bpf_output()`, `do_event_pipe()`. Uses `perf_buffer__new_raw()` with `PERF_SAMPLE_RAW | PERF_SAMPLE_TIME`.
- Dependencies/integration: Consumes parsed map FDs from common helpers, requires libbpf perf-buffer support, and shares JSON/plain output machinery.
- Risks and study notes: `cpu` and `index` must be supplied together for single-source mode; callback interprets the record buffer as either `perf_event_sample` or `perf_event_lost` based on `header.type`; only valid for perf event array maps.
