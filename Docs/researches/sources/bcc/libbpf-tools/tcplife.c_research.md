# Research: sources/bcc/libbpf-tools/tcplife.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcplife.c`
User-space CLI for TCP lifetime summaries. It sets PID/family/port filters in rodata, tokenizes local/remote port lists, opens a perf buffer, and prints addresses, ports, KB sent/received, and session duration. Important integration point: port filters are passed as raw `short` values and compared directly against tracepoint fields, so any byte-order expectations must match the kernel event format exactly.
