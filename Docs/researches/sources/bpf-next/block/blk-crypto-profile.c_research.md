# Research: sources/bpf-next/block/blk-crypto-profile.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-crypto-profile.c`
- Purpose: device-independent inline-encryption profile and keyslot management, including allocation, reuse, eviction, capability handling, and wrapped-key helper dispatch.
- Important symbols/config: `struct blk_crypto_keyslot`; profile init/destroy (`blk_crypto_profile_init()`, `blk_crypto_profile_destroy()`), keyslot lifecycle (`blk_crypto_get_keyslot()`, `blk_crypto_put_keyslot()`, `__blk_crypto_evict_key()`), PM-aware hardware entry wrappers (`blk_crypto_hw_enter/exit`), capability helpers (`__blk_crypto_cfg_supported()`, `blk_crypto_intersect_capabilities()`, `blk_crypto_has_capabilities()`, `blk_crypto_update_capabilities()`).
- Dependencies: `blk_crypto_profile` fields from public headers, runtime PM, lockdep dynamic keying, waitqueues/LRU idle-slot list, hash table keyed by `struct blk_crypto_key *`, and low-level ops supplied by drivers or fallback.
- Integration role: this is the reusable middle layer between upper block code and hardware/fallback-specific `ll_ops`; drivers register a profile on the queue and upper layers consume it uniformly.
- Risks: keyslot lookup hashes by key pointer identity, not key bytes; eviction assumes no outstanding refs and warns on violations; PM and lock ordering are delicate because device resume can recursively touch profile state.
- Study notes: the main control flow is "lookup existing slot under read lock; otherwise wait for idle slot under write lock, program it, publish in hash, then refcount it."
