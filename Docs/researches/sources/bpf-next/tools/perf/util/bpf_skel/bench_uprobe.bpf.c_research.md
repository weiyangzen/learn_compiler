# Research: sources/bpf-next/tools/perf/util/bpf_skel/bench_uprobe.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bench_uprobe.bpf.c`
- Purpose: minimal benchmark BPF program for uprobe/uretprobe overhead measurement.
- Important symbols/config: global counters `nr_uprobes`, `nr_uretprobes`; four programs: empty and `bpf_trace_printk` variants for entry/return.
- Dependencies/integration: depends only on `vmlinux.h` and tracing macros; intended for perf bench harness elsewhere.
- Risks: `bpf_trace_printk` is intentionally slow/noisy and for benchmarking only; globals are non-percpu shared counters.
- Study notes: useful as a minimal reference for uprobe section naming and `BPF_UPROBE/BPF_URETPROBE` usage.
