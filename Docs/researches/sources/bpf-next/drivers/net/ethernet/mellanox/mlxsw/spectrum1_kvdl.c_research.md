# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_kvdl.c

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_kvdl.c`
- Purpose: Spectrum-1 KVD linear allocator, partitioning the linear KVD space into fixed-size allocation classes and exposing occupancy to devlink resources.
- Important symbols/configuration:
  - Fixed partition layout: `SINGLE` (1-entry allocs), `CHUNKS` (32-entry allocs), `LARGE_CHUNKS` (512-entry allocs) over the linear KVD range.
  - `struct mlxsw_sp1_kvdl_part_info` describes index range, allocation quantum, and child devlink resource ID per partition.
  - `mlxsw_sp1_kvdl_alloc_size_part()` chooses the smallest partition whose allocation size can satisfy the requested entry count.
  - `mlxsw_sp1_kvdl_part_init()` optionally resizes partitions from devlink resource sizes; absent overrides preserve compiled defaults.
  - Occupancy callbacks (`mlxsw_sp1_kvdl_*_occ_get`) register against devlink resources for total linear and per-partition usage reporting.
- Dependencies: Spectrum resource IDs/names from `spectrum.h`, devlink resource sizing/occupancy APIs via core helpers, and Linux bitmap operations.
- Integration role:
  - Selected by `mlxsw_sp1_init()` as `kvdl_ops`.
  - Works with Spectrum-1 resource registration logic in `spectrum.c` and child-resource registration in `mlxsw_sp1_kvdl_resources_register()`.
- Risks:
  - Fragmentation is structural: large requests can only fit partitions with sufficient allocation quantum, while smaller partitions cannot coalesce.
  - `free()` identifies the partition solely by index range; invalid indices are ignored.
  - Devlink-driven resizing rewrites partition boundaries sequentially, so mis-sized child resources could distort the assumed compiled layout.
- Study notes:
  - This allocator is software-only bitmap management; unlike Spectrum-2 it does not synchronize frees with firmware via an explicit delete register.
  - The per-partition devlink resources directly explain the `linear/singles/chunks/large_chunks` resource hierarchy declared in `spectrum.h`.
