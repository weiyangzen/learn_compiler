# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eswitch.h

Source group: `group-002565-1143ebbc748f`
Grouped report: `Docs/researches/groups/group-002565-1143ebbc748f_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/eswitch.h`
- **Purpose:** Central data model and API surface for mlx5 e-switch support, with full definitions under `CONFIG_MLX5_ESWITCH` and stubbed no-op fallbacks otherwise.
- **Important symbols/configuration:** Defines `struct mlx5_vport`, `struct mlx5_eswitch`, `struct mlx5_eswitch_fdb`, `struct mlx5_esw_offload`, ingress/egress ACL state, QoS attachment state, peer/host function tracking, metadata flags, and iterator macros over vports/representors; exposes all major operations for mode control, vport config, offloads rules, devlink port functions, vport-table caching, metadata handling, VHCA mapping, and notifier registration.
- **Dependencies:** Includes core kernel networking/devlink headers plus mlx5 device/vport/fs headers and local support modules like MPFS, FS chains, SF, conntrack sample handling, and representor/offloads declarations.
- **Integration role:** This header is the shared contract between `eswitch.c`, `eswitch_offloads.c`, ACL/QoS code, representor code, and external mlx5 subsystems consuming e-switch services.
- **Risks:** The type is large and heavily feature-conditional, so field ownership is spread across many translation units; iterator macros depend on xarray marks and on EC-SR-IOV range assumptions; API consumers must respect mode-specific semantics even when the prototypes do not encode them.
- **Study notes:** The most important structural split is `fdb_table.legacy` vs `fdb_table.offloads`; the other key split is persistent vport identity/state in `struct mlx5_vport` versus dynamic runtime attachments such as ACLs, reps, QoS nodes, and metadata.
