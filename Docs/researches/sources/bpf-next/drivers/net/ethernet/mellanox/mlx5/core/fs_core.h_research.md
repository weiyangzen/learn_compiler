# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_core.h

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_core.h`
- Purpose: central internal header for mlx5 flow steering. It defines the in-memory object model for namespaces, priorities, flow tables/groups/entries/rules, counter objects, and steering backends.
- Important symbols: `struct fs_node` is the common tree node with locking, refcounting, versioning, and HW/SW delete hooks. `struct mlx5_flow_table`, `struct mlx5_flow_group`, `struct fs_fte`, and `struct mlx5_flow_rule` build the flow graph. `struct mlx5_flow_root_namespace` adds backend-specific state and `chain_lock`.
- Configuration/constants: FDB chain/prio constants (`FDB_TC_MAX_CHAIN`, `FDB_TC_MAX_PRIO`, etc.) encode tc/eswitch flow-table layout assumptions. `MLX5_ST_SZ_DW_MATCH_PARAM` computes match buffer size with a compile-time reserved-field check.
- Dependencies: Linux core types (`refcount`, `rhashtable`, `llist`, `xarray`, semaphores/mutex/list APIs), public mlx5 flow headers, and steering backend headers `fs_dr.h` and `fs_hws.h`.
- Integration role: this header is the ABI between fs core, flow-table management, rule programming, counter handling, and backend-specific DR/HWS implementations. Many C files rely on the unions and enum modes here to select FW/SW/HWS ownership.
- Risks: multiple objects have backend unions keyed only by mode/owner, so misuse can corrupt the wrong representation. Locking is split across node RW semaphores, FT mutexes, and root `chain_lock`; callers must respect object-specific comments such as `next_ft` access rules.
- Study notes: understand the object tree and the `MLX5_CAP_FLOWTABLE_TYPE` dispatch macro first; most higher-level FS code will be manipulating these structs indirectly through helper APIs.
