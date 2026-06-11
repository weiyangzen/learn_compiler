# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg_unix_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sendmsg_unix_prog.c`
Purpose: Unix-domain sendmsg rewrite and deny coverage. `sendmsg_unix_prog()` rewrites `sun_path` through `bpf_sock_addr_set_sun_path()` and validates resulting buffer/length; `sendmsg_unix_deny_prog()` rejects. Dependencies mirror the recvmsg Unix file, but on send path.
