# Research: sources/bpf-next/tools/perf/trace/beauty/socket.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/socket.c`
Formats socket protocol and socket option level arguments using generated `IPPROTO_*` and `SOL_*` arrays, with a special-case `SOL_SOCKET` numeric value for arches where it differs from `1`. Integration is domain-sensitive: protocol beautification only triggers for `AF_INET`/`AF_INET6`, otherwise the raw integer is kept.
