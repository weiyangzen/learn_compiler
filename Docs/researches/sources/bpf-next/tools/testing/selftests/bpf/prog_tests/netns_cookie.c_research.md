# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netns_cookie.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netns_cookie.c`
- Purpose: validates retrieval of network-namespace cookies from several BPF hook types and cross-checks them with socket `SO_NETNS_COOKIE`.
- Important symbols/config: attaches sockops, sk_msg verdict, TCX ingress on loopback, and cgroup_skb programs; after one IPv6 send, compares cookie values recorded in maps and `.bss` against `getsockopt(SO_NETNS_COOKIE)`.
- Dependencies/integration: uses `netns_cookie_prog.skel.h`, cgroups, socket maps, TCX attach/detach via `bpf_prog_attach_opts()`/`detach_opts()`, and real socket traffic.
- Risks/study notes: good cross-hook consistency test; the cleanup path explicitly detaches TCX, which matters for stateful attach styles.
