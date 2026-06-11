# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/connect_ping.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/connect_ping.c`
- Purpose: validates cgroup connect hooks for ping sockets (`SOCK_DGRAM` + `IPPROTO_ICMP/ICMPV6`), checking per-family invocation counts and optional forced bind addresses via BSS `do_bind`.
- Dependencies/integration: sets up isolated net/mount namespaces, remounts `/sys`, mounts `sysfs` and `bpffs`, configures loopback addresses, then attaches `connect_v4_prog` and `connect_v6_prog` from `connect_ping.skel.h`. Risks/study notes: highly environment-sensitive due to namespace, mount, sysctl, and `ip` command dependencies; `subtest()` trusts BPF-updated BSS counters and resulting `getsockname()` state.
