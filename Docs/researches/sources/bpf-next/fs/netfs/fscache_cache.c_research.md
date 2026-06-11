# Research: sources/bpf-next/fs/netfs/fscache_cache.c

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/fscache_cache.c`
- Purpose: FS-Cache cache-record management: lookup/create by name, refcounting, state transitions, access pinning, withdrawal, and procfs enumeration.
- Important symbols:
  - Global registry/synchronization: `fscache_caches`, `fscache_addremove_sem`, `fscache_clearance_waiters`.
  - Allocation/lookup: `fscache_alloc_cache()`, `fscache_lookup_cache()`, `fscache_acquire_cache()`.
  - Lifetime/state: `fscache_put_cache()`, `fscache_relinquish_cache()`, `fscache_add_cache()`, `fscache_withdraw_cache()`.
  - Access gating: `fscache_begin_cache_access()`, `fscache_end_cache_access()`, `fscache_io_error()`.
  - Procfs support: `fscache_caches_seq_ops`.
- Dependencies/integration:
  - Uses cache state helpers and tracepoints from the wider FS-Cache subsystem plus procfs `seq_file` when enabled.
  - Serves as the shared cache registry that netfs/volume/object layers can attach to.
- Risks:
  - Two-tier lifetime model (`ref` plus `n_accesses`) is subtle: state transitions must prevent new accesses while waiting for old ones to drain.
  - Name assignment/reuse logic around unnamed caches is intentionally flexible and could be a source of surprising behavior if callers assume one-name/one-object identity.
  - Cache withdrawal depends on correct state transitions and wakeups on `n_accesses` reaching zero.
- Study notes:
  - The key design split is “object lifetime” vs “temporarily pinning active use”.
  - Procfs output exposes operational state concisely: refcount, volumes, objects, accesses, state letter, and name.
