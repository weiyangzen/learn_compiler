# Research: sources/bpf-next/tools/perf/trace/beauty/sockaddr.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/sockaddr.sh`
Builds `socket_families[]` from the perf-local `socket.h` copy, excluding `AF_UNIX`/`AF_MAX` aliases from output. It exists because these beauty generators intentionally use isolated header copies rather than polluting normal toolchain include paths.
