# Research: sources/bpf-next/include/net/netfilter/nf_tables_ipv6.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_tables_ipv6.h`
The IPv6 analogue of the IPv4 helper header, using `ipv6_find_hdr()` to resolve transport protocol and fragment offset and falling back to `nft_set_pktinfo_unspec()` on parse failure. Its behavior is config-gated by `CONFIG_IPV6`, and malformed ingress packets increment IPv6 stats; the main risk is that transport-offset discovery can fail on extension-header complexity or oversize offsets.
