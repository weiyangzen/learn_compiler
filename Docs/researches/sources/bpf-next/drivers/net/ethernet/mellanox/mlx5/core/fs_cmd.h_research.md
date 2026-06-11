# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.h

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.h`
- **Purpose/integration:** Declares the flow-steering command backend interface (`struct mlx5_flow_cmds`) and a small public helper surface for counters, default backend selection, and root/L2 table operations.
- **Key symbols/deps:** The vtable covers flow table/group/FTE lifecycle, root updates, packet reformat, modify header, namespace peer/create/destroy, match definer, and capability discovery. `mlx5_fs_cmd_is_fw_term_table()` is a tiny inline flag check used by higher layers.
- **Risks/study notes:** This header is the seam between generic steering logic (`fs_core.c`) and backend implementations (FW/DR/HWS/stubs). Any added callback must be implemented consistently across all backends.
