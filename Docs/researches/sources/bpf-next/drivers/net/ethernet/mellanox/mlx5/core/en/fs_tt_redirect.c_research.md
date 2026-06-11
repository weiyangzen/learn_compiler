# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.c`
- Purpose: creates dedicated traffic-type redirect flow tables for UDP dport matching and generic ethertype matching, and rewires TTC defaults into them.
- Key symbols: internal table owners `mlx5e_fs_udp` and `mlx5e_fs_any`; creation/destruction APIs `mlx5e_fs_tt_redirect_udp_create/destroy`, `mlx5e_fs_tt_redirect_any_create/destroy`; rule adders `mlx5e_fs_tt_redirect_udp_add_rule`, `mlx5e_fs_tt_redirect_any_add_rule`.
- Dependencies/integration: uses mlx5 flow tables/groups/rules, TTC default-destination forwarding, and `mlx5e_fs_*` accessors from `en/fs.h`; refcounted so multiple users can share the redirect tables.
- Risks/study notes: table sizes reserve a huge match group (`BIT(16)`) plus a default group; enable/disable works by mutating TTC destinations, so failures leave partial steering rewrites possible; unsupported traffic types map to `-EINVAL`.
