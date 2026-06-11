# Research: sources/bpf-next/tools/perf/trace/beauty/socket_type.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/socket_type.c`
Formats socket type arguments by splitting base type from flag bits (`SOCK_TYPE_MASK` vs `SOCK_CLOEXEC`/`SOCK_NONBLOCK`) and backfilling several constants. The explicit switch is chosen because some ABIs override numeric socket types, so a generated table would be less trustworthy here.
