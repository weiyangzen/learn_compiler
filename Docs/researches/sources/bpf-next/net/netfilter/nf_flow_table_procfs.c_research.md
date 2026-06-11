# Research: sources/bpf-next/net/netfilter/nf_flow_table_procfs.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_procfs.c`
- Purpose: exposes per-CPU flowtable workqueue counters under procfs.
- Important symbols: `nf_flow_table_cpu_seq_*`, `nf_flow_table_init_proc()`, `nf_flow_table_fini_proc()`.
- Dependencies: procfs `proc_create_net`, `seq_file`, per-cpu `net->ft.stat`.
- Integration role: debugging/observability companion to flow offload async work; paired with per-net alloc/free in `nf_flow_table_core.c`.
- Risks: stats are simple snapshots without aggregation; consumers must understand values are per-CPU and not synchronized totals.
- Study notes: exported format is just `wq_add`, `wq_del`, `wq_stats`.
