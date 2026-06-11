# Research: sources/bpf-next/net/llc/llc_proc.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_proc.c`
- Purpose: `/proc/net/llc/{socket,core}` introspection for sockets and LLC2 internal state.
- Important symbols: seq ops `llc_seq_socket_ops` and `llc_seq_core_ops`; `llc_conn_state_names[]`; init/exit via `llc_proc_init()`/`llc_proc_exit()`.
- Dependencies: walks global `llc_sap_list` under RCU plus per-SAP `sk_lock`, and reads connection internals from `struct llc_sock`.
- Integration role: observability/debug surface for live socket inventory, queue sizes, timers, and connection flags.
- Risks/study notes: iteration is delicate because the seq walker may hold `sap->sk_lock` across callbacks and only releases it in `stop()` or when moving SAPs. Output is `init_net`-scoped and based on the global SAP list, not per-net proc trees.
