# Research: sources/bpf-next/tools/testing/selftests/net/nettest.c

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/nettest.c`
- Purpose: large generic networking test utility used by many selftests to exercise client/server communication, namespace switching, binding rules, device pinning, multicast, TCP MD5, pktinfo/cmsg paths, XFRM UDP encapsulation, and address expectation checks.
- Important symbols/configuration: central `struct sock_args`; modes for server/client/both via fork+IPC; helpers for namespace switching, device resolution, address parsing, socket option setup, send/recv loops, expected-address/device validation; CLI parser is extensive.
- Dependencies: broad libc/Linux networking surface: TCP/UDP/raw sockets, netns `setns`, XFRM, MD5SIG/TCP_MD5SIG_EXT, pktinfo, multicast, VRF-like device binding, getopt-long.
- Integration role: reusable binary substrate for many higher-level networking selftests; it is more a test framework component than a single test.
- Risks: very feature-dense, so subtle interactions are possible; some error handling mixes return-code conventions; `try_broadcast` is global state; both-mode forks and cross-namespace behavior can complicate debugging.
- Study notes: good entry points are `struct sock_args`, `do_server()`, `do_client()`, `connectsock()`, and `msg_loop()`; MD5 support includes prefix and optional ifindex binding, which is unusual and important.
