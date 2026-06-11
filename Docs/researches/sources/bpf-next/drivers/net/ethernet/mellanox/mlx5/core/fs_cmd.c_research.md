# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fs_cmd.c`
- **Purpose/integration:** Firmware-command backend for the generic flow-steering core. It supplies the `struct mlx5_flow_cmds` vtable used by namespaces/tables/groups/FTEs, plus flow counter, packet reformat, modify-header, match-definer, and root-table programming helpers.
- **Key symbols/deps:** Real implementations (`mlx5_cmd_create_flow_table`, `mlx5_cmd_set_fte`, `mlx5_cmd_modify_header_alloc`, etc.) build IFC command buffers with `MLX5_SET/GET`; stub implementations return success or `-EOPNOTSUPP` for unsupported table types. Notable logic includes shared-FDB root propagation to LAG peers and “extended destination” handling for multi-destination encap uplink/vport cases.
- **Risks/study notes:** `mlx5_cmd_set_fte()` is the ABI-heavy core: it translates software destinations/actions into firmware destination records, counter lists, ASO execution, VLAN push fields, and optional packet reformat/modify-header IDs; mistakes here directly corrupt HW programming. Capability checks are scattered and asymmetric: some paths warn then fail, others silently stub.
