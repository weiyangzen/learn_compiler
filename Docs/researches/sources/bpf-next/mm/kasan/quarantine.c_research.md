# Research: sources/bpf-next/mm/kasan/quarantine.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/quarantine.c`
Implements generic-KASAN quarantine: freed slab objects are held in per-CPU and global FIFO-like queues before actual reuse, improving UAF detection. Core structures are `qlist_head`, per-CPU `cpu_quarantine`, global batch array, and `remove_cache_srcu` for safe cache-wide eviction.

Important functions are `kasan_quarantine_put()`, `kasan_quarantine_reduce()`, `kasan_quarantine_remove_cache()`, and CPU hotplug hooks that toggle per-CPU queue availability. Dependencies include slab internals, per-CPU data, raw spinlocks, SRCU, cpuhotplug, and `kasan_get_free_meta()` metadata.

Integration role is allocator-side delayed reuse for generic mode only; tag-based modes bypass it. Risks are concurrency-heavy: IRQ disabling, SRCU protection, CPU offline handling, and cache-specific draining all exist to avoid losing quarantined objects or corrupting queues. Study note: the separation between per-CPU fast path and batched global reclamation is the main design to understand.
