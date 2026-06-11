# Research: sources/bcc/libbpf-tools/tcptracer.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcptracer.bpf.c`
eBPF tracer for TCP connect/accept/close events. It uses `sockets` (TID -> `sock *`) to bridge kprobe entry/return, `tuplepid` to remember the initiating process across later `tcp_set_state`, and emits `TCP_EVENT_TYPE_CONNECT`, `ACCEPT`, and `CLOSE` records via `events`. The key study point is correlation logic: `tcp_set_state` does not run in the original process context, so the tuple-to-pid map is the critical integration mechanism.
