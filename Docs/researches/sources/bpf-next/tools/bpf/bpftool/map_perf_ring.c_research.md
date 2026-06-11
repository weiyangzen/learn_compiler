# Research: sources/bpf-next/tools/bpf/bpftool/map_perf_ring.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/map_perf_ring.c`
- Purpose: implements `bpftool map event_pipe` for consuming `BPF_MAP_TYPE_PERF_EVENT_ARRAY` events through libbpf’s perf buffer interface.
- Important symbols: `struct event_pipe_ctx`, `print_bpf_output()`, `do_event_pipe()`, and signal-driven shutdown via `int_exit()`.
- Configuration: uses `PERF_SAMPLE_RAW | PERF_SAMPLE_TIME`, software event type `PERF_COUNT_SW_BPF_OUTPUT`, `MMAP_PAGE_CNT=16`, optional `cpu` and `index` selectors.
- Dependencies: libbpf perf buffer APIs, shared map parsing from `main.h`, signal handling, and JSON helpers for structured event output.
- Integration role: specialized runtime consumer for perf-event-array maps exposed under the broader `map` command set.
- Risks: global `stop` and signal handlers make it process-wide; only supports perf-event-array maps; JSON output preserves raw payload bytes but does not decode record-specific schemas beyond sample/lost cases.
- Study notes: useful reference for how bpftool bridges kernel perf ring records into either hex/plain or JSON array output.
