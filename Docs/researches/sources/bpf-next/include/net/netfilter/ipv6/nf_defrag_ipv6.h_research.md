# Research: sources/bpf-next/include/net/netfilter/ipv6/nf_defrag_ipv6.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/ipv6/nf_defrag_ipv6.h`
Purpose: IPv6 defragmentation and fragment-cache interface for netfilter/conntrack. Important symbols are enable/disable/init/cleanup/gather prototypes and `struct nft_ct_frag6_pernet` holding sysctl/fqdir state. Dependencies include skb/types/sysctl/fqdir internals; integration role is the IPv6 fragment-reassembly service used by conntrack and nftables CT features. Risks/study notes: this is namespace-scoped stateful machinery; gather/init lifecycle must be paired correctly.
