# Research: sources/bpf-next/net/ipv6/calipso.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/calipso.c`
- Purpose: CALIPSO (RFC 5570) option handling for IPv6 security labels, including DOI registration, socket/request/packet option mutation, and label-mapping cache.
- Important symbols: DOI registry (`calipso_doi_*`), cache buckets/entries (`calipso_map_cache_*`), option generation/parsing (`calipso_genopt()`, `calipso_opt_find()`, `calipso_opt_insert()`, `calipso_opt_del()`), and NetLabel integration via `struct netlbl_calipso_ops ops`.
- Dependencies: NetLabel security attributes/cache APIs, IPv6 hop-by-hop option layout, CRC-CCITT validation, RCU/list/refcount primitives, socket IPv6 tx options, request sockets, skb header mutation helpers.
- Integration role: exposes CALIPSO operations to NetLabel, lets sockets and SYN request sockets carry CALIPSO hop options, and lets packet paths add/remove/interpret CALIPSO labels.
- Risks: option-length/alignment math is subtle; cache code appears to hash/check different byte ranges (`calipso_cache_check()` uses key bytes starting after TLV header, while `calipso_cache_add()` computes hash from `calipso_ptr`), which is worth verifying; DOI removal invalidates the entire cache, so reader/update ordering matters.
- Study notes: read `calipso_opt_find()` carefully because it defines overwrite/delete behavior for existing hop options; then compare socket, request-socket, and skb mutation paths to see how one encoding routine serves all three.
