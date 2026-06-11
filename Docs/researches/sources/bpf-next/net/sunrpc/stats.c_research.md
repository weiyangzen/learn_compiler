# Research: sources/bpf-next/net/sunrpc/stats.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/stats.c`
- **Purpose:** Exposes client/server RPC statistics via `/proc/net/rpc` and maintains per-operation I/O latency/byte counters for RPC clients.
- **Important symbols:** `rpc_proc_show`, `svc_seq_show`, `rpc_alloc_iostats`, `rpc_count_iostats_metrics`, `rpc_count_iostats`, `rpc_clnt_show_stats`, `rpc_proc_register`, `svc_proc_register`, `rpc_proc_init`.
- **Procfs role:** `rpc_proc_show` dumps generic client protocol counters from `struct rpc_stat`; `svc_seq_show` dumps server counters from `struct svc_stat`; per-net proc directory is created under `net->proc_net` as `rpc`.
- **Dependencies/integration:** Tied to `rpc_program` / `rpc_version` / `rpc_procinfo` tables, transport `print_stats` hooks, per-op `cl_metrics`, and SunRPC per-net state (`sunrpc_net.proc_net_rpc`).
- **Risk points:** Stats are intentionally approximate snapshots; counts can race with live updates. Per-op aggregation in `rpc_clnt_show_stats` walks parent-clone chains and assumes matching `cl_metrics` layout.
- **Study notes:** Useful companion file for understanding how procedure tables in `rpcb_clnt.c` or service version tables become user-visible counters.
