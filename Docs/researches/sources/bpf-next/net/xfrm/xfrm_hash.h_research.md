# Research: sources/bpf-next/net/xfrm/xfrm_hash.h

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_hash.h`
- Purpose: provides inline hash functions for XFRM addresses, selectors, SPIs, sequence numbers, and indexes across IPv4/IPv6.
- Important symbols: `__xfrm4_addr_hash`, `__xfrm6_addr_hash`, prefix helpers `__bits2mask32`, `__xfrm6_pref_hash`, selector/address hashers `__sel_hash`/`__addr_hash`, and table bucket helpers `__xfrm_dst_hash`, `__xfrm_src_hash`, `__xfrm_spi_hash`, `__xfrm_seq_hash`, `__idx_hash`.
- Dependencies: uses `xfrm_address_t`, `xfrm_selector`, socket families, and Jenkins hash helpers.
- Integration role: defines how SAs/policies/selectors are bucketed for lookup structures elsewhere in net/xfrm.
- Risks: selector hashing can return `hmask + 1` as a sentinel when prefix lengths are too short, so callers must treat that as invalid/non-bucket; prefix/hash behavior is integral to lookup performance and collision patterns.
- Study notes: IPv6 hashing mixes whole-word prefix hashing plus partial-word masking, so prefix-based policy lookup behavior is encoded here rather than in table code.
