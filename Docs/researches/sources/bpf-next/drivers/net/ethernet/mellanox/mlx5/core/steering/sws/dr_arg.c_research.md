# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_arg.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_arg.c`
- Purpose: manages pools of modify-header argument objects used when pattern/argument offload is supported.
- Important symbols: `dr_arg_pool_alloc_objs()` allocates one firmware object covering a range and slices it into software `mlx5dr_arg_obj`s; `mlx5dr_arg_get_obj()` picks a chunk-sized object and programs its contents via `mlx5dr_send_postsend_args()`.
- Dependencies: domain capability bits for argument granularity/max allocation, command create/destroy for header-modify-argument objects, send path for programming data, list+mutex-based free pools.
- Integration role: backing store for modify-header and decap actions that use shared patterns plus per-rule arguments.
- Risks: chunk-size classes are coarse (`<=8/16/32/64` actions); object range math depends on capability logs; failures after allocation must return objects to the pool correctly.
- Study notes: `mlx5dr_arg_get_obj_id()` adds `obj_offset` to the base firmware object id, so the “id” consumed by hardware is a range-relative index, not a standalone object handle.
