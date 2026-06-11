# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_skc_to_unix_sock.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_skc_to_unix_sock.c`
fentry test for converting a generic socket kernel object into `struct unix_sock *` with `bpf_skc_to_unix_sock()`. On a target PID, it extracts an abstract UNIX socket path into global `path`. Integration-wise it validates typed socket casts and safe nested field access on UNIX domain sockets.
