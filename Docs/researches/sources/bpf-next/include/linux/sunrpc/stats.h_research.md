# Research: sources/bpf-next/include/linux/sunrpc/stats.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/stats.h`
Purpose: legacy aggregate client/server RPC statistics plus procfs registration hooks. Important symbols/config: `struct rpc_stat`, `struct svc_stat`, proc registration helpers, and `svc_seq_show()`, all `CONFIG_PROC_FS` gated. Dependencies/integration: complements the more detailed per-procedure metrics in `metrics.h`. Risks/study notes: statistics are simple counters, not synchronized histories; no-procfs builds silently disable visibility.
