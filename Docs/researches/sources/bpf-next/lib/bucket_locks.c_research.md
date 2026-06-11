# Research: sources/bpf-next/lib/bucket_locks.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bucket_locks.c`
- Purpose: allocate/free hashed spinlock arrays for bucketized data structures.
- Important symbols: `__alloc_bucket_spinlocks()` computes lock count from `max_size` and `cpu_mult`, allocates with `kvmalloc_objs`, initializes `spin_lock_init` and lockdep map; `free_bucket_spinlocks()` frees with `kvfree`.
- Dependencies/config: behavior differs under `CONFIG_PROVE_LOCKING` by capping `nr_pcpus`; relies on caller-provided lock class name/key.
- Integration role: shared helper for hash/bucket subsystems that want a power-of-two lock table sized by CPU count.
- Risks: `locks_mask = size - 1` assumes caller/requested size is suitable for masking semantics; no explicit power-of-two rounding is visible despite comment claiming it.
- Study notes: the comment/documentation is worth comparing against actual `size` calculation.
