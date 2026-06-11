# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_sk.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_sk.c`
Purpose: broad cgroup sockopt interception with storage-backed custom options and selective bypass/override of kernel handling. It exercises netns cookie helpers, AF_NETLINK bypass, raw-socket TCP saved-SYN access, custom handling for `IP_FREEBIND`, `SO_SNDBUF`, `TCP_CONGESTION`, `TCP_ZEROCOPY_RECEIVE`, and a custom level stored in `socket_storage_map`. Study note: the file is both policy logic and helper-availability coverage; the `page_size` behavior is important for large user buffers.
