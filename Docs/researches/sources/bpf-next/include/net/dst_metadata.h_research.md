# Research: sources/bpf-next/include/net/dst_metadata.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dst_metadata.h`
Purpose: metadata-backed fake dsts for tunnels, HW port muxing, MACsec, and XFRM. Important symbols: `enum metadata_type`, `struct metadata_dst`, metadata extractors (`skb_metadata_dst()`, `skb_tunnel_info()`, `skb_xfrm_md_info()`), comparison helper, alloc/free APIs, and tunnel metadata construction/unclone helpers. Dependencies/integration: overlays metadata on top of `dst_entry`, integrates with tunnel receive paths, lwtunnel metadata, and optional `dst_cache` inside `ip_tunnel_info`. Risks/study notes: callers must distinguish true routing dsts from `DST_METADATA`; tunnel compare logic uses `memcmp()` over variable-length option storage; unclone paths may need to duplicate embedded dst-cache state correctly.
