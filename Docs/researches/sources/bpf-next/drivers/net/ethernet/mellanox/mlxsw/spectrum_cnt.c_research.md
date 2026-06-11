# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.c`
- Purpose: allocates and tracks hardware counter entries from a global counter pool, split into sub-pools for flow and RIF counters.
- Important symbols:
  - `mlxsw_sp_counter_sub_pool` describes one logical slice: entry size resource, devlink resource IDs/names, bank count, base index, occupancy.
  - `mlxsw_sp_counter_pool` owns the global bitmap allocator, lock, total occupancy, and flexible array of sub-pools.
  - Static `mlxsw_sp_counter_sub_pools[]` defines `FLOW` and `RIF` pool policies.
- Allocation model:
  - `mlxsw_sp_counter_resources_register()` registers the top-level devlink resource and sub-resources based on firmware-reported pool/bank sizes and static bank-count policy.
  - `mlxsw_sp_counter_pool_init()` reads actual resource sizes, registers occupancy callbacks, allocates the usage bitmap, and initializes sub-pool metadata.
  - `mlxsw_sp_counter_alloc()` finds a free region in the bitmap inside the selected sub-pool, reserving `entry_size` consecutive bits.
- Integration role:
  - This file is the allocator backend for modules that need counter indices, while devlink resource accounting exposes pool pressure.
  - Consumers call `mlxsw_sp_counter_alloc/free()` using `enum mlxsw_sp_counter_sub_pool_id`.
- Dependencies: firmware resources via `mlxsw_core_res_*`, devlink resource APIs, atomic counters, bitmap helpers, spinlock-protected bitmap access.
- Risks / study notes:
  - `sub_pool->size` and `entry_size` are in entry units from resources; allocator correctness depends on those units matching the bitmap semantics.
  - Sub-pools may have non-integer usable tails; the overflow guard in `mlxsw_sp_counter_alloc()` is important.
  - Resource registration assumes static bank partitioning; `WARN_ON(total_bank_config > div64_u64(pool_size, bank_size) + 1)` is a consistency check worth tracing.
