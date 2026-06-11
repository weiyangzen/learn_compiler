# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg4_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg4_prog.c`
Purpose: cgroup `recvmsg4` address rewrite for IPv4 sockets. It filters family and type, calls `get_set_sk_priority()`, then forces `user_ip4`/`user_port` to fixed server values. Integration role is positive recvmsg address-rewrite coverage for IPv4.
