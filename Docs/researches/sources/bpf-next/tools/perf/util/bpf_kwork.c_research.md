# Research: sources/bpf-next/tools/perf/util/bpf_kwork.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_kwork.c`
- Purpose: perf-side BPF tracing/report path for kernel work runtime or latency summaries across IRQ, softirq, and workqueue classes.
- Important symbols/config: `struct work_key`, `struct report_data`, `struct kwork_class_bpf`, per-class `load_prepare` functions selecting which BPF programs autoload; timestamp globals `ts_start/ts_end`.
- Dependencies/integration: drives `kwork_trace.bpf.c`, uses `perf_kwork` callbacks like `add_work`, and optional CPU/name filter maps.
- Risks: global `skel`; class support is hardcoded and only a subset of `kwork` classes is handled; name lookup duplicates strings from BPF maps and depends on `MAX_KWORKNAME` staying synced with BPF code.
- Study notes: the main control flow is open skeleton -> disable all autoload -> enable per selected class/report mode -> load -> populate filters -> attach -> later iterate `perf_kwork_report`.
