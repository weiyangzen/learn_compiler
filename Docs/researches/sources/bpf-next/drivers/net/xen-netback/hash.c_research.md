# Research: sources/bpf-next/drivers/net/xen-netback/hash.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/xen-netback/hash.c`
- Purpose: Xen netback packet-hash support. Computes and caches Toeplitz hashes for IPv4/IPv6 flows, exposes control-plane setters for hash algorithm/flags/key/mapping, and dumps state in debugfs.
- Important symbols: cache helpers `xenvif_add_hash()`, `xenvif_find_hash()`, `xenvif_flush_hash()`; datapath helper `xenvif_set_skb_hash()`; control handlers `xenvif_set_hash_alg()`, `xenvif_set_hash_key()`, `xenvif_set_hash_mapping_size()`, `xenvif_set_hash_mapping()`.
- Dependencies/integration: Uses Xen grant-copy operations to import guest-provided hash keys/mappings, flow dissector APIs for packet parsing, and RCU list handling for the cache. Consumers are other xen-netback files via declarations in `common.h`.
- Risks: `xenvif_find_hash()` updates `entry->seq` under RCU read lock without extra locking; that is intentional here but worth remembering when evaluating cache ordering guarantees. Hash mapping updates are staged through the inactive mapping bank then flipped with `mapping_sel`.
- Study notes: Hashing is disabled when `alg == NONE`. The fast path first rejects unsupported L3 types, then uses flow dissection to choose 2-tuple or 4-tuple material depending on enabled hash flags.
