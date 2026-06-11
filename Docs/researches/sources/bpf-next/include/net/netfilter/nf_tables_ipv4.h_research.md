# Research: sources/bpf-next/include/net/netfilter/nf_tables_ipv4.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_tables_ipv4.h`
Provides inline helpers to populate and validate `nft_pktinfo` for IPv4 packets in regular and ingress contexts. The key study point is offset handling: validate helpers use `skb_header_pointer()` and compute absolute transport offsets, while ingress helpers work from already-pulled headers and update IPv4 stats on truncation or header errors.
