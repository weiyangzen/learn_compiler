# Research: sources/bpf-next/net/netfilter/nft_tunnel.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/nft_tunnel.c`
- Purpose: nftables netdev-family tunnel support, both as read-only expression (`tunnel`) and mutable tunnel metadata object (`NFT_OBJECT_TUNNEL`).
- Key symbols: `struct nft_tunnel`, `nft_tunnel_get_eval()`, `struct nft_tunnel_obj { struct metadata_dst *md; ... }`, nested parsers for IPv4/IPv6/VXLAN/ERSPAN/Geneve options.
- Dependencies: `metadata_dst`, `ip_tunnel_info`, `vxlan_metadata`, `erspan_metadata`, `geneve_opt`, netlink nested attribute policies.
- Integration role: expression exposes tunnel path/id into registers; object builds a `metadata_dst` and attaches it to `skb_dst`, shaping egress tunnel metadata for later consumers.
- Risks/study notes: parser enforces one option-family at a time except multiple Geneve options; `opts->len` growth and `IP_TUNNEL_OPTS_MAX` bounds are critical ABI constraints; dump path mirrors parser structure and is useful for studying netlink encoding symmetry.
