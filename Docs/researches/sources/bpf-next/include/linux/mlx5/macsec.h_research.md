# Research: sources/bpf-next/include/linux/mlx5/macsec.h

Source group: `group-003785-dbb7fdc68081`
Grouped report: `Docs/researches/groups/group-003785-dbb7fdc68081_research.md`

## `sources/bpf-next/include/linux/mlx5/macsec.h`
- Purpose: optional MACsec header exposing RoCE-related MACsec flow programming helpers when `CONFIG_MLX5_MACSEC` is enabled.
- Important symbols/configuration: `struct mlx5_macsec_event_data` packages `macsec_fs`, `macdev`, a flow-steering id, and TX/RX direction. The four function prototypes separate generic RoCE rule add/delete from SA-specific rule add/delete.
- Dependencies: the file itself does not include the types it uses (`sockaddr`, `list_head`, `u32`, `bool`, `mlx5_macsec_fs`), so it depends on prior/transitive includes at use sites.
- Integration role: bridges MACsec flow steering with RoCE address/GID handling, using caller-supplied TX/RX rule lists and MACsec FS context.
- Risks: the entire API disappears when `CONFIG_MLX5_MACSEC` is off, so callers must guard usage. The loose typing around `void *macdev` and external rule lists means ownership and list consistency are easy places for mistakes.
- Study notes: the visible split is between coarse RoCE rule management and per-SA rule management. Directionality is explicit (`is_tx`), and GID index appears to be a key lookup input across the add/delete paths.
