# Research: sources/bpf-next/net/netfilter/nft_meta.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_meta.c`
Purpose: the large metadata subsystem for nftables, providing get/set `"meta"` expressions, inner-meta support, offload mappings for a subset of keys, and optionally a secmark object. Important symbols are `nft_meta_get_eval()`, `nft_meta_set_eval()`, key-specific helpers for interfaces, sk uid/gid, cgroup, time, secpath, sdif, `nft_meta_select_ops()`, and optional `nft_secmark_obj_type`. Dependencies/integration: spans skb metadata, devices, sockets, routing dsts, xfrm, random, static branch `nft_trace_enabled`, inner parsing hooks, and offload dissector keys. Risks/study notes: key coverage is highly conditional on config and hook/family context; many getters break on unavailable context, and only a small subset is offloadable.
