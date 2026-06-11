# Research: sources/bcc/examples/networking/tcp_mon_block/src/tcp_mon_block.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tcp_mon_block/src/tcp_mon_block.c`
- Purpose: mixed kprobe/tracepoint/tc eBPF program that records forbidden outbound TCP connections from selected PIDs and drops matching packets at egress.
- Key symbols/config: maps `monitored_connections`, `allow_list`, `pid_list`, perf outputs `blocked_events` and `verbose_events`; `trace_connect_entry()` populates blocked connection keys at `tcp_connect`, `handle_egress()` drops matching packets, and `TRACEPOINT_PROBE(sock, inet_sock_set_state)` cleans up on close.
- Integration/risk/study notes: good example of multi-hook policy composition; policy is IPv4-only, `allow_list` is global by destination IP rather than per-PID, and static `VERBOSE_OUTPUT` is toggled by Python source rewriting rather than a runtime knob.
