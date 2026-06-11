# Research: sources/bpf-next/include/linux/bpf_local_storage.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_local_storage.h`
- Purpose: internal framework for object-local BPF storage maps, with fast per-object lookup plus map-global tracking for cleanup.
- Important symbols:
  - `struct bpf_local_storage_map` extends `bpf_map` with hash buckets, bucket log, element size, and cache index.
  - `struct bpf_local_storage_data` holds backpointer to the storage map plus aligned user data.
  - `struct bpf_local_storage_elem` links one storage payload into both the owning object’s list and the map’s bucket list; state bits include `SELEM_*`.
  - `struct bpf_local_storage` is the owner-side container: small cache, hlist of elems, owner pointer, lock, mem charge, and refcount.
  - `bpf_local_storage_lookup()` provides cache-hit fast path plus RCU list fallback.
  - Allocation/linking/update/free APIs manage both owner-side and map-side membership.
- Configuration/state:
  - Cache size is fixed at `16`.
  - `BPF_LOCAL_STORAGE_MAX_VALUE_SIZE` is derived from kmalloc and stack/element overhead limits.
  - `DEFINE_BPF_STORAGE_CACHE()` builds a reusable cache-index allocator.
- Dependencies: `linux/bpf.h`, `filter.h`, RCU lists, hashing, BPF memory allocator, BTF, spinlocks.
- Integration role: shared substrate for task/socket/inode/etc. storage map types; the object itself owns element lifetime, while the map defines value layout and global cleanup visibility.
- Risks:
  - Commented ownership model is subtle: the map is not the primary owner.
  - Lockless lookup relies on RCU and cache coherency of `smap` pointers.
  - Dual-link/unlink state (`map` and `storage`) must be kept consistent; state flags suggest complex teardown sequencing.
- Study notes: understand the split between `bpf_local_storage` (per owner) and `bpf_local_storage_map` (global map definition) before reading implementations.
