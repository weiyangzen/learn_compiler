# Research: sources/bpf-next/tools/testing/selftests/net/reuseport_addr_any.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseport_addr_any.c`
- Purpose and role: regression test ensuring a socket bound to a specific address is preferred over `INADDR_ANY`/`in6addr_any` members of the same reuseport group.
- Important symbols and dependencies: `build_rcv_fd()`, `connect_and_send()`, `receive_once()`, and `run_one_test()` which deliberately creates wildcard sockets both before and after the specific-address socket. Covers UDP/TCP for IPv4, IPv6, and IPv4-mapped-IPv6.
- Risks and study notes: selection bugs often depend on creation order, so the “before and after” construction is the key test design detail. Uses epoll only to identify which listener won.
