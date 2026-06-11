# Research: sources/bpf-next/tools/testing/selftests/net/reuseport_dualstack.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseport_dualstack.c`
- Purpose and role: regression test for dual-stack SO_REUSEPORT selection: when AF_INET and AF_INET6 listeners coexist on equivalent local addresses, IPv4 traffic must prefer AF_INET listeners.
- Important symbols and dependencies: `build_rcv_fd()` creates reuseport groups, `send_from_v4()` sends loopback IPv4 traffic, `test()` receives once and reads `SO_DOMAIN` from the winning socket, `setup_netns()` isolates state.
- Risks and study notes: tests both small and large UDP groups because the kernel has different lookup paths above 10 sockets. It checks family preference only, not load-balancing distribution within a family.
