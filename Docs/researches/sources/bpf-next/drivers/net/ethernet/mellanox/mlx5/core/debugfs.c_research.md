# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/debugfs.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/debugfs.c`
- Purpose: builds the mlx5 `debugfs` tree for device/global state, command stats, page counters, and per-resource inspection for QPs/EQs/CQs/VHCA ID.
- Key symbols: global `mlx5_debugfs_root`; init/cleanup pairs for `qp/eq/cq/pages/cmdif/vhca`; `average_read`, `reset_write`, `slots_read`; per-resource readers `qp_read_field`, `eq_read_field`, `cq_read_field`; generic tree helpers `add_res_tree` / `rem_res_tree`.
- Dependencies/integration: uses Linux `debugfs`, mlx5 command/query helpers (`mlx5_cmd_exec_inout`, `mlx5_core_query_cq`), xarray-backed `dev->cmd.stats`, and resource-private `dbg` pointers stored on `mlx5_core_qp`, `mlx5_eq`, `mlx5_core_cq`.
- Risks/study notes: debugfs is optional and mostly best-effort; many queries allocate and synchronously hit firmware on read; `dbg_read` reconstructs parent `mlx5_rsc_debug` from flexible-array layout, so struct layout assumptions are critical; failures often return zero/empty data rather than hard errors.
