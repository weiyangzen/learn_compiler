# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ptrn.c

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ptrn.c`
**Purpose.** Manages a cache of modify-header “patterns” stored in ICM so identical action patterns can be reused instead of reallocated and reposted.

**Important symbols/configuration.** `struct mlx5dr_ptrn_mgr` owns the domain, an ICM pool, an LRU-like list, and `modify_hdr_mutex`. `dr_ptrn_compare_modify_hdr()` compares cached hardware actions; `COPY` actions compare full 64 bits, others compare only the low 32 bits because inline data is later zero-masked. `dr_ptrn_alloc_pattern()` rounds action count up to a power-of-two chunk size and enforces at least `DR_CHUNK_SIZE_8` granularity. `mlx5dr_ptrn_cache_get_pattern()` either finds and refcounts an existing pattern or allocates one, zeros inline payload for `SET`/`ADD`/`INSERT_INLINE`, and posts it to hardware.

**Dependencies.** Depends on `dr_types.h`, `mlx5_ifc_dr_ste_v1.h` action layouts, ICM allocation APIs, `mlx5dr_send_postsend_pattern()`, Linux list/mutex/refcount helpers, and `MLX5_GET/SET`.

**Integration role.** Sits on the modify-header action path as a deduplication/cache layer; it complements the direct modify-header chunk allocation path in `dr_ste.c` when pattern/argument support exists.

**Risks.** Cache correctness depends on subtle compare semantics for action encodings. Posting to hardware occurs while holding the mutex, so hardware send failures or long latencies directly serialize callers. Destroy warns if the cache is not empty, so reference leaks will surface here.

**Study notes.** The key design detail is that cached pattern data is stored in a masked form because later execution ORs arguments into the pattern. That explains why comparison treats `COPY` differently from data-carrying actions.
