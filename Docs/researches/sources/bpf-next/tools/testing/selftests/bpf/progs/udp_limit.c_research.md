# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/udp_limit.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/udp_limit.c`
Purpose: cgroup socket lifecycle test that limits concurrent UDP sockets and tracks storage cleanup. Important symbols: globals `invocations`, `in_use`; `sk_map` (`BPF_MAP_TYPE_SK_STORAGE`); programs `sock` and `sock_release`. Dependencies/integration: uses `bpf_sk_storage_get()` with create flag in `cgroup/sock_create` and lookup in `cgroup/sock_release`. Risks/study: comment notes release hook is not run when create hook rejects the socket; `in_use` therefore models policy-sensitive lifecycle asymmetry.
