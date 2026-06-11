# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.c`
- Purpose: builds TTC (traffic-type classifier) flow tables that steer packets by L3/L4/tunnel/IPsec traffic type to per-type destinations.
- Key symbols: `struct mlx5_ttc_table` contains flow groups, per-traffic-type rules, optional tunnel rules, and an IPsec-rule refcount mutex; `mlx5_ttc_get_fs_groups()` selects flow-group layouts based on L4-type match support and `ipsec_rss`; `mlx5_create_ttc_table_groups()` / `mlx5_create_inner_ttc_table_groups()` lay out groups for TCP/UDP, generic L4, L3, any, and optional ESP/decrypted-ESP buckets; `mlx5_generate_ttc_table_rules()` and inner variant create default rules; `mlx5_ttc_create_ipsec_rules()` overlays decrypted-ESP outer/inner classifiers that forward to normal TIR destinations.
- Dependencies/integration/risks: depends on namespace-specific field-support caps, tunnel protocol caps, flow-table APIs, and IPsec-specific match fields. The rule/group layout is capability-sensitive; ESP handling is special-cased and reference-counted, so consumers must pair create/destroy correctly.
