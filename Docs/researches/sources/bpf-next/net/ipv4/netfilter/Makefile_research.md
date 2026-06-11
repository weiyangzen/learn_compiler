# Research: sources/bpf-next/net/ipv4/netfilter/Makefile

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/Makefile`
- Purpose: build map from config symbols to IPv4 netfilter object files/modules.
- Important entries: ties `CONFIG_IP_NF_*` and `CONFIG_NF_*_IPV4` to legacy iptables/arptables cores, per-table modules, matches/targets, defrag, NAT helpers, and nftables IPv4 helpers; `nf_nat_snmp_basic` is a composed object with generated ASN.1 output.
- Dependencies: Kconfig symbol names must match; generated header dependency for `nf_nat_snmp_basic_main.o` is explicit.
- Integration role: this is the concrete compilation manifest for the subset under `net/ipv4/netfilter`.
- Risks: module composition for helpers like SNMP is slightly nontrivial; duplicate-sounding symbols (`NF_DUP_IPV4` vs `NFT_DUP_IPV4`) map to different modules.
- Study notes: use it to understand which files are standalone modules versus core support code.
