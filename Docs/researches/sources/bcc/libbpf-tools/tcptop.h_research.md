# Research: sources/bcc/libbpf-tools/tcptop.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcptop.h`
Shared key/value schema for per-session traffic accounting. `struct ip_key_t` stores addresses, PID, task name, ports, and family; `struct traffic_t` stores sent/received byte totals. This header defines the exact hash-map ABI consumed by `tcptop.c`.
