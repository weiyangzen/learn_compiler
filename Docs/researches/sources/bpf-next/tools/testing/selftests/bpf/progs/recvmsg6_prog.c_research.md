# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg6_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg6_prog.c`
Purpose: IPv6 counterpart to `recvmsg4_prog.c`. It validates family and type, calls `get_set_sk_priority()`, then rewrites `user_ip6[]` and `user_port` to fixed constants. Study note: the address constants cover a full 128-bit rewrite path.
