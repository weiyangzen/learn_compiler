# Research: sources/bcc/libbpf-tools/tcpstates.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpstates.h`
Shared event ABI for TCP state transitions. It carries 128-bit source/destination address storage, socket address, timestamp, transition delta, PID, old/new states, family, ports, and task name. This header is what lets the user-space formatter reconstruct both narrow and wide display modes.
