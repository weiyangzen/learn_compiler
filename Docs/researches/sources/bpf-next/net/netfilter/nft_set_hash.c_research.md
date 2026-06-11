# Research: sources/bpf-next/net/netfilter/nft_set_hash.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_hash.c`
- Purpose: contains two hash-backed set families: resizable `rhashtable` with timeout/eval/gc support, and simpler fixed-bucket hlist hashes including a 32-bit-key fast path.
- Important symbols: `struct nft_rhash`, `struct nft_rhash_elem`, `nft_rhash_lookup/update/gc/walk`, `struct nft_hash`, `nft_hash_lookup_fast()`, and exported set types `nft_set_rhash_type`, `nft_set_hash_type`, `nft_set_hash_fast_type`.
- Dependencies/integration: relies on `rhashtable`, nft dynset helpers, per-set GC transactions, generation masks, jhash, reciprocal bucket scaling, and optional expression GC callbacks.
- Risks: `nft_rhash_deactivate()` returns `&he->priv` even if lookup fails, which is a visible null-deref risk; the GC path is subtle and sequence-based to avoid racing ruleset updates; the plain hash backends do not support timeout/eval features.
- Study notes: `rhash` is the feature-rich backend for dynamic/time-based sets; `hash`/`hash_fast` are smaller and simpler, with `hash_fast` specializing `klen == 4` to a single-word jhash and direct key compare.
