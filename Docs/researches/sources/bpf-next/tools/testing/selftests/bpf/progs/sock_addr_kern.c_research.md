# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sock_addr_kern.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_addr_kern.c`
Purpose: thin syscall wrappers around test kfuncs operating on kernel sockets. Functions initialize, close, connect, bind, listen, sendmsg, and query socket names through `bpf_kfunc_*` helpers. Integration role is exposing kernel-socket operations to the selftest harness.
