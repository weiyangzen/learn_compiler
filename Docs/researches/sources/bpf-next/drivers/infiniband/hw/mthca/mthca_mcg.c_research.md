# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mcg.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mcg.c`
- Purpose: manages multicast group membership (MGM/AMGM tables) for the `mthca` InfiniBand HCA, including attach/detach and table allocator lifecycle.
- Important symbols: `struct mthca_mgm` mirrors firmware MGM layout; `find_mgm()` walks the hash-chain using `mthca_MGID_HASH`, `mthca_READ_MGM`, and `next_gid_index >> 6`; `mthca_multicast_attach()` adds a QP to an existing/allocated group; `mthca_multicast_detach()` removes a QP and may collapse/free AMGM nodes.
- Dependencies: uses mailbox command path (`mthca_alloc_mailbox`, `mthca_*MGM` cmds), allocator helpers (`mthca_alloc_init`, `mthca_alloc`, `mthca_free`), and `dev->mcg_table.mutex` for serialization.
- Integration role: backs `attach_mcast` / `detach_mcast` provider ops and relies on `dev->limits.num_mgms/num_amgms` from profile setup.
- Risks: linked-list integrity is firmware-format-sensitive (`next_gid_index` bit shifting), full MGM returns `-ENOMEM`, and detach logic rewrites head entries in place; corruption here can orphan AMGM entries or leak allocator slots.
- Study notes: the head hash bucket is itself an MGM slot; empty bucket is encoded by zero GID, while overflow chain lives in AMGM allocator space.
