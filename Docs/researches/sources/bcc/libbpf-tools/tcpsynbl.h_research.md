# Research: sources/bcc/libbpf-tools/tcpsynbl.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpsynbl.h`
Shared histogram schema for SYN backlog summaries. `MAX_SLOTS` fixes the log2 bucket count and `struct hist` is the map value. No other shared state exists.
