# Research: sources/bpf-next/include/linux/if_ether.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_ether.h`
- Purpose: kernel-side Ethernet helpers on top of UAPI Ethernet constants.
- Important symbols: `MAC_ADDR_STR_LEN`, `eth_hdr()`, `skb_eth_hdr()`, `inner_eth_hdr()`, plus declarations for `eth_header_parse()` and `sysfs_format_mac()`.
- Dependencies/integration: depends on `sk_buff` and standard Ethernet UAPI definitions; used pervasively throughout networking.
- Risks: `skb_eth_hdr()` assumes TX-path-style `skb->data` already points at the Ethernet header; using it in the wrong context is a common footgun.
- Study notes: minimal but foundational; distinguish `skb_mac_header()` accessors from direct `skb->data` access.
