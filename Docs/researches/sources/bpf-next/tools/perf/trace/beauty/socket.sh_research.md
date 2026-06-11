# Research: sources/bpf-next/tools/perf/trace/beauty/socket.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/socket.sh`
Generates two arrays from headers: `socket_ipproto[]` from `uapi/linux/in.h` and `socket_level[]` from the perf-local socket header, then emits `DEFINE_STRARRAY(socket_level, "SOL_")`. Like the other generators, it is fragile to macro formatting but produces compact direct-index lookups.
