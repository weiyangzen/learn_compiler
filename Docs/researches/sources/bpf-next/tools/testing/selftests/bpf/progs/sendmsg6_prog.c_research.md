# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg6_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg6_prog.c`
Purpose: IPv6 sendmsg rewrite matrix. It includes a main UDP rewrite path, a v4-mapped destination rewrite, a wildcard destination rewrite, a preserve-destination pass-through program, and an unconditional deny program. Study note: this file covers several address-family corner cases in cgroup sendmsg hooks.
