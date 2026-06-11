# Research: sources/bpf-next/tools/perf/util/bpf_ftrace.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_ftrace.c`
- Purpose: perf ftrace latency mode backed by a BPF skeleton that measures function or tracepoint-pair latency and builds histograms/stats.
- Important symbols/config: global `skel`; `perf_ftrace__latency_prepare_bpf()`, `*_start_bpf`, `*_stop_bpf`, `*_read_bpf`, `*_cleanup_bpf`. Configures bucket sizing, CPU/task filters, and attaches either kprobe/kretprobe pair or raw tracepoint pair.
- Dependencies/integration: consumes `struct perf_ftrace`, its filter/event lists, CPU/thread maps, and `func_latency.bpf.c` maps/BSS/rodata.
- Risks: only supports exactly one function filter or exactly two events; uses global skeleton, so not multi-instance-safe; returns `/dev/null` FD purely for polling compatibility.
- Study notes: `skel->bss->min = INT64_MAX` is needed so BPF-side min tracking works; read with `func_latency.bpf.c` to map rodata flags to runtime behavior.
