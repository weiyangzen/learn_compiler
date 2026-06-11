# Research: sources/bpf-next/crypto/cryptd.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cryptd.c`
- Implements `cryptd`, the software async wrapper daemon for lskcipher, ahash, and AEAD algorithms. It maintains per-CPU queues serviced by a workqueue, wraps child sync algorithms in async Crypto API instances, and exports helper alloc/free APIs for `cryptd_aead`; key pieces are queue management, request rewrapping, refcounted lifetime handling, and per-type template creation.
- Integration role is to make synchronous software algorithms look asynchronous for callers or subsystem layering. Risks/study notes: request completion rewrites callbacks/data fields, BH locking plus workqueue handoff is subtle, refcounting defers tfm freeing until queued work drains, and the wrapper intentionally refuses to wrap already-async algorithms.
