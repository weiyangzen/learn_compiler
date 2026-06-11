# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sock_destroy_prog_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_destroy_prog_fail.c`
Purpose: negative load test showing `bpf_sock_destroy` is not allowed from `tp_btf/tcp_destroy_sock`. The body simply calls the kfunc and expects verifier rejection. Integration role is permission-scope documentation for the kfunc.
