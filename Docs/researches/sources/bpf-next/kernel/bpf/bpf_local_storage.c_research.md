# Research: sources/bpf-next/kernel/bpf/bpf_local_storage.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/bpf_local_storage.c`
- Purpose: generic owner-attached local-storage engine reused by cgroup/inode and other owner types.
- Important symbols: `struct bpf_local_storage_map`, `bpf_selem_alloc/free/link/unlink`, `bpf_local_storage_update()`, `bpf_local_storage_alloc()`, `bpf_local_storage_destroy()`, `bpf_local_storage_map_alloc/free()`, cache-index management.
- Core model: each owner has one `bpf_local_storage` containing a list of per-map elements; each map has hashed buckets of those same elements; updates must keep owner-list and map-bucket views consistent.
- Dependencies: map-specific callbacks for owner storage pointer and optional charging, RCU plus Tasks Trace grace periods, bucket spinlocks and per-owner locks, BTF record helpers for value copy/special-field cleanup.
- Integration role: shared implementation for all `bpf_local_storage_*` map types; owner-specific wrappers only provide pointer acquisition, free hooks, and helper prototypes.
- Risks: very concurrency-heavy; code has explicit lockless/race fallback paths (`bpf_selem_unlink_nofail`) and documents unlikely leak scenarios when lock acquisition fails; memory charging/un-charging must stay paired across owner/map unlink paths.
- Study notes: the important invariant is dual linking of each `selem` into both owner storage and map bucket, with RCU-delayed freeing only after both links are gone.
