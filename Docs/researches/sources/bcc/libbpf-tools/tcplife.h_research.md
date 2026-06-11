# Research: sources/bcc/libbpf-tools/tcplife.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcplife.h`
Shared ABI for lifetime tracking. `struct ident` is the intermediate sock-keyed identity cache, and `struct event` is the emitted summary record with 128-bit address storage, timestamps, byte counters, PID, ports, family, and comm. This header ties the tracepoint-based BPF logic to the formatted session summary.
