# Research: sources/bpf-next/net/xfrm/xfrm_inout.h

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_inout.h`
- Purpose: tiny header utility layer for extracting inner IP metadata into `XFRM_MODE_SKB_CB` and reconstructing BEET headers.
- Important symbols: `xfrm4_extract_header`, `xfrm6_extract_header`, `xfrm6_beet_make_header`, `xfrm4_beet_make_header`.
- Dependencies: uses IPv4/IPv6 header helpers and `XFRM_MODE_SKB_CB`.
- Integration role: shared by input/output paths to preserve TOS/TTL/fragment/flow-label fields across encapsulation and decapsulation.
- Risks/study notes: these helpers are small but central to mode correctness; IPv6 versions are compiled out without `CONFIG_IPV6`, with `WARN_ON_ONCE` fallback.
