# Research: sources/bpf-next/net/ipv4/tcp_sigpool.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_sigpool.c`
Purpose: shared per-CPU pool for TCP-related async hash contexts plus per-CPU scratch buffers, reducing repeated crypto allocation overhead.

Important symbols/configuration:
- Pool metadata: `struct sigpool_entry`, global `cpool[]`, `cpool_populated`, `cpool_mutex`.
- Scratch management: `sigpool_reserve_scratch()`, `sigpool_scratch_free()`, per-CPU `sigpool_scratch.pad` guarded by `local_lock_t`.
- Pool lifecycle: `tcp_sigpool_alloc_ahash()`, `tcp_sigpool_get()`, `tcp_sigpool_release()`, async cleanup work.
- Per-use session API: `tcp_sigpool_start()`, `tcp_sigpool_end()`, `tcp_sigpool_algo()`.
- Payload hashing helper: `tcp_sigpool_hash_skb_data()` walks linear data, page frags, and frag-list skbs.

Dependencies and integration role:
- Depends on Linux crypto ahash API, RCU/BH locking, per-CPU storage, and workqueues.
- Intended for TCP auth/signature features that repeatedly hash skb payloads.
- `needs_key` is stored from crypto flags, implying callers may need algorithm-specific key setup elsewhere.

Risks:
- Lifetime model is subtle: pool entry refcount, cloned `crypto_ahash`, RCU-protected scratch replacement, and local BH lock must all line up.
- `tcp_sigpool_hash_skb_data()` returns `1` on crypto update failure rather than a negative errno, which callers must interpret consistently.
- Pool capacity is bounded by `PAGE_SIZE / sizeof(struct sigpool_entry)`.

Study notes:
- Focus on the two layers separately: long-lived shared pool entries vs short-lived per-call cloned requests.
- The `__cond_acquires(0, RCU_BH)` / `__releases(RCU_BH)` annotations on start/end matter for safe use.
