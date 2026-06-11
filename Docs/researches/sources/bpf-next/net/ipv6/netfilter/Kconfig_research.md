# Research: sources/bpf-next/net/ipv6/netfilter/Kconfig

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/Kconfig`
Purpose: Kconfig surface for IPv6 netfilter, nftables IPv6 support, legacy ip6tables, matches, targets, NAT, logging, defrag, socket lookup, and tproxy.

Important symbols/configuration: top-level toggles `IP6_NF_IPTABLES_LEGACY`, `NF_TABLES_IPV6`, `IP6_NF_IPTABLES`, `NF_DEFRAG_IPV6`, then per-module options such as `IP6_NF_MATCH_*`, `IP6_NF_TARGET_*`, `NF_DUP_IPV6`, `NF_REJECT_IPV6`, `NFT_*_IPV6`. Several entries are compatibility selectors that simply pull in generic xtables functionality.

Dependencies: many options hinge on `NETFILTER_ADVANCED`, `NF_CONNTRACK`, `NFT_COMPAT`, `SECURITY`, or legacy xtables enablement.

Integration role: determines which code in `net/ipv6/netfilter/` is built and whether it is built-in or modular; also documents intended user-facing features and compatibility layers.

Risks: feature presence can differ significantly between legacy ip6tables and nftables paths; some options are backwards-compat wrappers rather than standalone implementations, so reading this file alone can overstate the amount of IPv6-specific code.

Study notes: use this file with the Makefile to map config symbols to object files. The nesting clearly separates nftables-only pieces from legacy ip6tables modules.
