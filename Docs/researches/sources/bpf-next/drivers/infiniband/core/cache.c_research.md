# Research: sources/bpf-next/drivers/infiniband/core/cache.c

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/cache.c`
- `Purpose:` Implements the InfiniBand/RDMA core cache for GIDs, P_Keys, subnet prefix, LMC, and cached port state, plus async cache refresh/event dispatch.
- `Important symbols/configuration:` `struct ib_gid_table` is the central per-port cache with `mutex lock` for writers and `rwlock` for entry/state reads. `struct ib_gid_table_entry` uses `kref`, delayed free work, `ib_gid_attr`, optional retained netdev storage, and explicit states `INVALID/VALID/PENDING_DEL`. Default GID slots are tracked in `default_gid_indices`. Exported helpers include `rdma_find_gid*`, `rdma_query_gid`, `rdma_get_gid_attr`, `rdma_put_gid_attr`, `ib_get_cached_pkey`, and `ib_dispatch_event`.
- `Dependencies:` Linux workqueues, RCU, netdevice/VLAN helpers, RDMA cache interfaces, and provider callbacks such as `device->ops.add_gid/del_gid/query_gid/query_pkey`. Uses global `ib_wq` for deferred entry deletion and cache update tasks.
- `Integration role:` Serves as the shared lookup/update substrate for upper RDMA code: CM path resolution, netdev-driven RoCE GID maintenance, user-visible gid-table queries, and security hooks (`ib_security_cache_change`). Device setup/cleanup flows are `ib_cache_setup_one()`, `ib_cache_cleanup_one()`, and `ib_cache_release_one()`.
- `Risks and study notes:` Concurrency is the hard part: writers need both `table->lock` and the write side of `rwlock`, readers may hold references that defer actual deletion, and netdev release is RCU-delayed. Zero GIDs are intentionally filtered from the software cache for many paths. Study `find_gid()`, `add_modify_gid()`, `del_gid()`, and `ib_cache_event_task()` together to understand duplicate detection, default-slot policy, and event sequencing.
