# Research: sources/bcc/tools/tcptracer.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/tcptracer.py`
Purpose: CLI tracer for TCP connect/accept/close events across IPv4/IPv6 using embedded eBPF plus Python-side perf-buffer formatting. Important symbols: `tcp_ipv4_event_t`/`tcp_ipv6_event_t`, tuple maps `tuplepid_ipv4`/`tuplepid_ipv6`, `connectsock`, and probes `trace_connect_*`, `trace_tcp_set_state_entry`, `trace_close_entry`, `trace_accept_return`; Python rewrites `##FILTER_*##` placeholders from `--pid`, `--netns`, `--ipv4/--ipv6`, and prepends `filter_by_containers(args)`. Dependencies/integration: BCC `BPF`, `bcc.containers`, kernel TCP internals (`struct sock`, `inet_sock`, `tcp_set_state`, `inet_csk_accept`), and user-space address formatting via `inet_ntop`; it attaches multiple kprobes/kretprobes and emits perf events for terminal display. Risks/study notes: heavily tied to kernel socket layout and state transitions, stores `sock *` temporarily by `pid_tgid`, relies on tuple maps to recover initiator PID because `tcp_set_state` runs in another context, and explicitly documents that this multi-function/kernel-structure approach is fragile until static probes exist.
