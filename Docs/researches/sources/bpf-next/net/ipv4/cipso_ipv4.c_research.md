# Research: sources/bpf-next/net/ipv4/cipso_ipv4.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/cipso_ipv4.c`
- Purpose: implements CIPSO v4 labeled-IP option support for IPv4, including DOI registry, label-mapping cache, category/level translations, option generation/parsing/validation, and attachment/removal on sockets, request sockets, and skbs.
- Important symbols: DOI management via `cipso_v4_doi_add()`, `cipso_v4_doi_remove()`, `cipso_v4_doi_getdef()`; cache via `cipso_v4_cache_init()`, `cipso_v4_cache_check()`, `cipso_v4_cache_add()`, `cipso_v4_cache_invalidate()`; option/tag processing via `cipso_v4_genopt()`, `cipso_v4_getattr()`, `cipso_v4_validate()`, `cipso_v4_optptr()`; socket/skb attachment via `cipso_v4_sock_setattr()`, `cipso_v4_req_setattr()`, `cipso_v4_skbuff_setattr()`, plus matching delete helpers.
- Supported tag types: restricted bitmap (`CIPSO_V4_TAG_RBITMAP`), enumerated, ranged, and a local non-standard tag; mapping functions convert between host MLS data and on-wire encodings in both directions.
- Configuration/runtime knobs: global cache controls `cipso_v4_cache_enabled`, `cipso_v4_cache_bucketsize`; restricted-bitmap behavior knobs `cipso_v4_rbm_optfmt` and `cipso_v4_rbm_strictvalid`.
- Dependencies: NetLabel LSM security attributes and category maps, IPv4 option machinery (`ip_options_rcu`/`IPCB(skb)->opt`), RCU DOI list handling, auditing, ICMP error generation, and skb/header manipulation.
- Integration role: this is the NetLabel/CIPSO protocol engine for IPv4, sitting between LSM security labels and IPv4 IP-option encoding/parsing.
- Risks: correctness depends on subtle option-length/padding math; DOI/tag validation is security-sensitive; local tag acceptance is restricted to loopback and non-userspace paths; the DOI list uses a simple linear list, explicitly noted as potentially poor if DOI count grows.
- Study notes: split the file mentally into four layers: cache, DOI registry, level/category translators, and socket/skb option plumbing. The translators are the core protocol logic.
