# Research: sources/bpf-next/include/linux/mlx5/rsc_dump.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/rsc_dump.h`
- Purpose: interface for MLX5 resource-dump iteration.
- Important symbols: `enum mlx5_sgmt_type`, `struct mlx5_rsc_key`, opaque `struct mlx5_rsc_dump_cmd`, and the API trio `mlx5_rsc_dump_cmd_create()`, `mlx5_rsc_dump_cmd_destroy()`, `mlx5_rsc_dump_next()`.
- Configuration/ABI details: the segment-type enum covers hardware contexts, buffers, PRM query snapshots, menu, and terminate marker. `mlx5_rsc_key` carries a dump selector plus object indices/counts and requested size.
- Dependencies: includes `<linux/mlx5/driver.h>` and uses `struct page` in the iteration API.
- Integration role: provides a paged iterator over firmware/resource dump data, likely for diagnostics, crash analysis, or devlink-style introspection.
- Risks: callers must manage the opaque command lifetime and iterate until termination correctly. The semantic meaning of `index1/index2/num_of_obj1/num_of_obj2/size` is entirely type-dependent.
- Study notes: inspect implementation/callers for how `MLX5_SGMT_TYPE_MENU` is used to discover supported dump items and how `size` is negotiated across `mlx5_rsc_dump_next()` calls.
