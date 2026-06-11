# Research: sources/bpf-next/net/tipc/trace.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/trace.c`
Provides the concrete dump helpers used by TIPC tracepoints: `tipc_skb_dump()` and `tipc_list_dump()`, plus the global `sysctl_tipc_sk_filter` tuple that gates socket trace emission. The helpers serialize message headers, socket-buffer metadata, and queue snapshots into bounded text buffers sized by constants from `trace.h`.

Dependencies are the TIPC message accessor API and skb internals. Risks/study notes: output is intentionally lossy/summary-style, so trace interpretation depends on knowing which fields are included for each `msg_user` class; `sysctl_tipc_sk_filter` also couples observability behavior back into runtime sysctl configuration.
