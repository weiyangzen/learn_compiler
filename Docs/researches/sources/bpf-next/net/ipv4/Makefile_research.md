# Research: sources/bpf-next/net/ipv4/Makefile

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/Makefile`
- Purpose: object composition for the IPv4 stack.
- Important symbols/configuration: core always-built objects include `af_inet.o`, `tcp*.o`, `udp*.o`, `arp.o`, routing/FIB pieces, `ping.o`, `netlink.o`, `nexthop.o`; conditional objects are tied to Kconfig symbols like `CONFIG_NET_IPIP`, `CONFIG_INET_AH`, `CONFIG_TCP_CONG_BBR`, `CONFIG_BPF_SYSCALL`, `CONFIG_TCP_AO`, etc.
- Dependencies: mirrors the feature graph from `net/ipv4/Kconfig`; also shows composite objects `gre-y`, `fou-y`, `udp_tunnel-y`.
- Integration role: reveals which implementation files belong to the always-on IPv4 base and which are plugin-like features.
- ABI/build notes: `bpf_tcp_ca.o` only builds under `CONFIG_BPF_JIT=y` and `CONFIG_BPF_SYSCALL`; `cipso_ipv4.o` depends on `CONFIG_NETLABEL`.
- Risks: build inclusion can hide code paths during auditing; some capabilities exist only in certain config combinations.
- Study notes: this is the fastest map for locating where an IPv4 feature lives physically.
