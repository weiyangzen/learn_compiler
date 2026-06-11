# Research: sources/bcc/libbpf-tools/tcpconnlat.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpconnlat.c`
User-space front end for connection-latency events. It supports optional minimum-latency positional filtering, PID filtering, timestamp and local-port display, and chooses fentry or kprobe variants depending on kernel support. The main integration role is formatting address families and latency in milliseconds from the shared event struct.
