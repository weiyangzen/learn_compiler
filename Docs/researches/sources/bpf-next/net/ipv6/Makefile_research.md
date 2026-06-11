# Research: sources/bpf-next/net/ipv6/Makefile

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv6/Makefile`
- Purpose and role: build composition for the IPv6 networking subtree, defining the `ipv6.o` aggregate and which IPv6/XFRM/tunnel objects are built under specific Kconfig symbols.
- Important symbols and dependencies: `ipv6-y` core object list includes `udp.o` and `udp_offload.o`; conditional additions wire in sysctl, mroute, XFRM (`xfrm6_*`), procfs, SRv6, IOAM, FOU, UDP tunnel support (`ip6_udp_tunnel.o`), and standalone modules such as `ah6.o`, `esp6.o`, `ipcomp6.o`, `xfrm6_tunnel.o`.
- Risks and study notes: this file is the ABI/build map showing which IPv6 objects accompany the IPv4 UDP/XFRM pieces; useful for confirming cross-file integration boundaries without inferring hidden code paths.
