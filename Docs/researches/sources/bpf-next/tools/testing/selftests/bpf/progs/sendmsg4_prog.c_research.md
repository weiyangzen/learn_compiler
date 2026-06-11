# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg4_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg4_prog.c`
Purpose: IPv4 cgroup `sendmsg4` rewrite/deny coverage. `sendmsg_v4_prog()` rewrites source and destination only for expected UDP cases and rejects unexpected inputs; `sendmsg_v4_deny_prog()` always returns 0. Dependencies include `bpf_sockopt_helpers.h` for priority handling and endian helpers.
