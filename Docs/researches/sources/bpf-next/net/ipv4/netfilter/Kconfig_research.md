# Research: sources/bpf-next/net/ipv4/netfilter/Kconfig

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/Kconfig`
- Purpose: Kconfig surface for IPv4 netfilter, legacy iptables/arptables pieces, nf_tables IPv4 support toggles, NAT helpers, logging, duplication, and ARP support.
- Important configuration: `IP_NF_IPTABLES_LEGACY` gates classic iptables backend; `NF_TABLES_IPV4`, `NFT_*_IPV4` gate nftables IPv4 features; `IP_NF_FILTER`, `IP_NF_MANGLE`, `IP_NF_NAT`, `IP_NF_RAW`, `IP_NF_SECURITY` map to traditional tables; `IP_NF_ARPTABLES`, `IP_NF_ARPFILTER`, `IP_NF_ARP_MANGLE` cover ARP rules; `NF_DEFRAG_IPV4`, `NF_DUP_IPV4`, `NF_SOCKET_IPV4`, `NF_TPROXY_IPV4` enable helper subsystems.
- Dependencies: many symbols are thin compatibility selectors over generic xtables/nftables/conntrack features rather than standalone implementations.
- Integration role: this file determines which modules in the adjacent `Makefile` build and which compatibility layers exist in a given kernel.
- Risks: several entries are compatibility shims with defaults based on advanced/non-advanced mode; enabling legacy and nft backends together is supported but increases code surface and user-space ambiguity.
- Study notes: useful for mapping source files to build conditions before reading implementation.
