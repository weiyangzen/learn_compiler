# Research: sources/bpf-next/kernel/ucount.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/ucount.c`
- Purpose: per-user-namespace/per-uid accounting object management for namespace counts, inotify/fanotify-type counts, and rlimit-style hierarchical counters.
- Important symbols: `struct ucounts init_ucounts`; `alloc_ucounts()`/`put_ucounts()` manage hashed objects; `inc_ucount()`/`dec_ucount()` traverse the namespace ancestry chain; `inc_rlimit_get_ucounts()` and friends manage refcount-coupled rlimit counters.
- Dependencies/config: uses an RCU-protected nulls hash table keyed by `(user_ns, uid)`, sysctl registration under `CONFIG_SYSCTL`, and user namespace limit arrays.
- Integration role: supplies the generic counting substrate consumed by namespace creation code (`user`, `uts`, etc.) and per-user resource limit enforcement.
- Risks: ancestry updates must unwind correctly on partial failure; rlimit helpers intentionally couple count transitions with object references, which is subtle; sysctl table shape must stay synchronized with `UCOUNT_COUNTS`.
- Study notes: distinguish two layers: `ucount[type]` for bounded object counts and `rlimit[type]` for usage values. The former gates namespace/resource creation; the latter models hierarchical rlimit consumption.
