# Research: sources/bpf-next/net/ipv4/Kconfig

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/Kconfig`
- Purpose: main IPv4 feature configuration file covering routing, multicast, tunneling, IPsec transforms, diagnostics, TCP congestion control, and related protocol options.
- Important configuration blocks: `IP_MULTICAST`, `IP_ADVANCED_ROUTER`, `IP_MULTIPLE_TABLES`, `NET_IPIP`, `NET_IPGRE*`, `IP_MROUTE*`, `INET_AH`, `INET_ESP*`, `INET_IPCOMP`, `INET_DIAG*`, `TCP_CONG_ADVANCED`, congestion-control selections, `TCP_AO`, `TCP_MD5SIG`.
- Dependencies/selects: many symbols select shared infrastructure (`INET_TUNNEL`, `NET_IP_TUNNEL`, `FIB_RULES`, `XFRM_*`, `DST_CACHE`, `GRO_CELLS`, `NET_SOCK_MSG`, `STREAM_PARSER`), which explains object selection in `net/ipv4/Makefile`.
- Integration role: this file is the top-level policy surface controlling which IPv4 subsystems and protocol handlers are built, modularized, or exposed as defaults.
- Risks: defaults matter operationally, especially `DEFAULT_TCP_CONG`, `INET_DIAG`, and security/tunnel feature toggles; a lot of runtime behavior is gated indirectly by selects rather than obvious direct dependencies.
- Study notes: when reading C files below, cross-check their `CONFIG_...` guards and `obj-$(CONFIG_...)` lines against this file to understand whether code is always built, conditionally built-in, or modular.
