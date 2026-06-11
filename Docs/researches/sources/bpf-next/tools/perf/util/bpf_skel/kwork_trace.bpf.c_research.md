# Research: sources/bpf-next/tools/perf/util/bpf_skel/kwork_trace.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/kwork_trace.bpf.c`
- Purpose: BPF tracing program for kwork summary reports, measuring runtime or latency for IRQ, softirq, and workqueue activity.
- Important symbols/config: maps `perf_kwork_names`, `perf_kwork_time`, `perf_kwork_report`, CPU/name filters; helpers `trace_event_match()`, `do_update_*`; multiple tracepoint programs split by report mode.
- Dependencies/integration: controlled by `bpf_kwork.c`, which selects autoloaded programs by work class and report type.
- Risks: fixed `KWORK_COUNT` may cap tracked distinct work keys; name filtering is exact-prefix string compare against a single stored name; workqueue names come from `%ps`, which depends on kernel symbol formatting.
- Study notes: runtime mode tracks start/end execution, latency mode tracks raise/activate to execution-start.
