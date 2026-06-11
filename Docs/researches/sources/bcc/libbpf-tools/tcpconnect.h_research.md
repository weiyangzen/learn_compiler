# Research: sources/bcc/libbpf-tools/tcpconnect.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpconnect.h`
Shared flow keys and event ABI for outbound connect tracing. It defines IPv4/IPv6 tuple keys for aggregate maps and a perf `struct event` carrying addresses, task, timestamp, family, PID, UID, and ports. This header is central to both map key compatibility and perf decoding.
