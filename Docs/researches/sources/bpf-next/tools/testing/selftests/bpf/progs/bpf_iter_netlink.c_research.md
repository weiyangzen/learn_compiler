# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_netlink.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_netlink.c`
Netlink socket iterator that formats state, groups, memory counters, locks, drops, and inode, with helper `SOCK_INODE()` and selective `bpf_probe_read_kernel()` workarounds. Integration role is procfs-like netlink introspection and verifier coverage for nested kernel structs/container_of patterns.
