# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.h`
- Purpose: public/internal interface for the MACsec steering module.
- Key symbols: metadata encoding helpers (`MLX5_MACSEC_METADATA_MARKER`, `MLX5_MACSEC_RX_METADAT_HANDLE`, `mlx5_macsec_fs_set_tx_fs_id`, `MLX5_MACSEC_TX_METADATA`), limits (`MLX5_MACEC_RX_FS_ID_MAX`, `MLX5_MACSEC_NUM_OF_SUPPORTED_INTERFACES`), `struct mlx5_macsec_rule_attrs`, `struct mlx5_macsec_stats`, `enum mlx5_macsec_action`.
- Dependencies/integration: gated by `CONFIG_MLX5_MACSEC`; consumers call `mlx5_macsec_fs_init`, `mlx5_macsec_fs_add_rule`, `mlx5_macsec_fs_del_rule`, and stats helpers.
- Risks: metadata layout is ABI-like between steering rules and later packet consumers; typo-like macro name `MLX5_MACEC_RX_FS_ID_MAX` is visible API and cannot be casually renamed.
- Study notes: this header documents the key metadata contract for MACsec RX/TX matching more than the operational behavior.
