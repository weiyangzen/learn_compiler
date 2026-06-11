# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mptcpify.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcpify.c`
Purpose: force selected `update_socket_protocol` calls to return `IPPROTO_MPTCP` instead of TCP. Important symbols are global `pid` and `BPF_PROG(mptcpify)` filtering by process, family, type, and protocol. Dependency is fmod-ret attach semantics; study note is this is a narrow protocol-rewrite shim, not a full socket policy program.
