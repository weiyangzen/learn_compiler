# Research: sources/bcc/libbpf-tools/tcpconnlat.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpconnlat.h`
Shared event schema for connection-latency output. It stores source/destination addresses, `comm`, measured `delta_us`, event timestamp, `tgid`, family, local port, and destination port. Study note: `dport` remains in network byte order and is converted in user space.
