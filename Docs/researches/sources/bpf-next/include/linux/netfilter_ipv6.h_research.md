# Research: sources/bpf-next/include/linux/netfilter_ipv6.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_ipv6.h`
- Purpose: IPv6-specific netfilter helpers for extension-header detection, routing, fragmentation, checksums, and SYN-cookie hooks.
- Key symbols: `nf_ip6_ext_hdr()`, `ip6_rt_info`, `nf_ipv6_chk_addr()`, `nf_ip6_route()`, `nf_br_ip6_fragment()`, `nf_ip6_route_me_harder()`, cookie helpers, `nf_ip6_checksum()`.
- Dependencies/integration: conditionally layered over `CONFIG_NETFILTER` and `CONFIG_IPV6`, with bridge fragmentation using `nf_bridge_frag_data`.
- Risks/study notes: many helpers compile to failure stubs when IPv6 is disabled; extension-header classification is hard-coded and security-sensitive.
