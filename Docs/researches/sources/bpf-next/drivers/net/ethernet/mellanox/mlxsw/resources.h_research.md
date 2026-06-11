# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/resources.h

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/resources.h`
- Purpose: central resource-ID translation layer between driver-internal `enum mlxsw_res_id` values and hardware resource numeric IDs returned by firmware / registers.
- Important symbols:
  - `enum mlxsw_res_id` defines queried resources such as KVD sizes, ACL capacities, counters, LAG, RIF, NVE, plus internal-only derived sizes (`KVD_SINGLE_SIZE`, `KVD_DOUBLE_SIZE`, `KVD_LINEAR_SIZE`).
  - `static u16 mlxsw_res_ids[]` maps enum positions to hardware IDs; internal-only resources intentionally have no mapping entry.
  - `struct mlxsw_res` stores `valid[]` and `values[]` arrays indexed by `mlxsw_res_id`.
  - Access helpers/macros: `mlxsw_res_valid/get/set/parse()` and `MLXSW_RES_*` wrappers.
- Dependencies: Linux core types/macros from `<linux/kernel.h>` and `<linux/types.h>`; `ARRAY_SIZE()` and `WARN_ON()` are used in parsing/access paths.
- Integration role: other Spectrum code uses resource validity/value checks before enabling features, sizing KVD partitions, programming policers, registering devlink resources, and allocating tables.
- Risks:
  - `mlxsw_res_parse()` does linear search over `mlxsw_res_ids[]`; acceptable for init-time parsing but not designed for hot paths.
  - Missing mapping entries are silently ignored by `mlxsw_res_parse()`, so unsupported/new HW resources do not surface unless callers explicitly require validity.
  - `mlxsw_res_get()` only warns on invalid access and returns `0`, so misuse can degrade into incorrect sizing rather than hard failure.
- Study notes: internal resources are deliberately software-derived, so any logic relying on them must ensure they are populated elsewhere and not expected from hardware parsing.
