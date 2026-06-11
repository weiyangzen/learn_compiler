# Research: sources/bpf-next/tools/perf/util/bpf_skel/kwork_top.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/kwork_top.bpf.c`
- Purpose: BPF implementation for `kwork top`, recording runtime by IRQ/softirq/sched work item plus task metadata.
- Important symbols/config: task storage `kwork_top_task_time`, runtime maps `kwork_top_irq_time` and `kwork_top_works`, metadata map `kwork_top_tasks`, optional CPU filter, timestamps `from_timestamp/to_timestamp`.
- Dependencies/integration: driven from `bpf_kwork_top.c`; relies on `tp_btf/sched_switch`, IRQ, and softirq tracepoints.
- Risks: per-CPU/per-task aggregation can grow to `MAX_ENTRIES`; missing cleanup of `kwork_top_irq_time` entries means long runs may retain keys; struct/layout sync with userspace is required.
- Study notes: sched time is accounted between switches using task local storage, while IRQ/softirq use explicit entry/exit maps.
