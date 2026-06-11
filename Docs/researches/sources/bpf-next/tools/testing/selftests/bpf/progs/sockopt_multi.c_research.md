# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_multi.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_multi.c`
Purpose: cgroup sockopt chain-composition test. `_getsockopt_child()` expects kernel/previous stage value `0x80` and rewrites to `0x90`, `_getsockopt_parent()` expects `0x90` and rewrites to `0xA0`, and `_setsockopt()` increments `IP_TOS` by `0x10`. Integration role is explicitly multi-program sequencing.
