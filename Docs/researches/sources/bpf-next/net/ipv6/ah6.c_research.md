# Research: sources/bpf-next/net/ipv6/ah6.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/ah6.c`
- Purpose: IPv6 IPsec AH transform implementation for XFRM. It authenticates immutable parts of outbound packets and verifies/removes AH on inbound packets.
- Important symbols: `struct tmp_ext` saves/restores mutable IPv6 header/ext-header state; `AH_SKB_CB()` stores temporary crypto workspace on the skb; `ipv6_clear_mutable_options()` zeroes mutable TLV data and rewrites routing/home-address semantics before hashing; `ah6_output()` / `ah6_input()` are the main data paths; `ah6_init_state()` allocates `struct ah_data`, crypto hash state, and computes `header_len`.
- Dependencies: XFRM state/mode handling, async hash API (`crypto_ahash_*`), skb scatter-gather helpers, IPv6 extension-header parsing helpers, ICMPv6 PMTU/redirect handling, optional MIP6 support via `CONFIG_IPV6_MIP6`.
- Integration role: registered as `xfrm_type` and `xfrm6_protocol` for `IPPROTO_AH`; outbound path inserts/authenticates AH, inbound path verifies ICV then removes AH so upper layers see the original packet layout.
- Risks: correctness depends on exact treatment of mutable fields and extension headers; ESN handling adds extra authenticated data and header shuffling; async completion paths must free/restore state exactly once; several assumptions rely on prior validation of routing/home-address headers.
- Study notes: compare `ipv6_rearrange_rthdr()` and `ipv6_rearrange_destopt()` with RFC behavior, then trace how `skb_push`, `skb_network_header_len`, and `__skb_pull` reshape packet memory around AH insertion/removal.
