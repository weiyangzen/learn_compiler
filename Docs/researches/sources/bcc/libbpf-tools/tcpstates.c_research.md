# Research: sources/bcc/libbpf-tools/tcpstates.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpstates.c`
User-space loader/printer for TCP state changes. It parses timestamp/family/wide/local-port/remote-port options, pushes selected port numbers into BPF hash maps after load, and formats state names using `tcp_states[]`. One visible concern is argument parsing: `strtok(arg, ",")` mutates the original option string while a `strdup` copy is kept for later, so the validation pass and the map-population pass work on different buffers by design.
