# Research: sources/bpf-next/drivers/net/ethernet/mellanox/Makefile

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/Makefile`
- Purpose: top-level build manifest for Mellanox Ethernet drivers.
- Important symbols/configuration: conditionally descends into `mlx4/`, `mlx5/core/`, `mlxsw/`, `mlxfw/`, and `mlxbf_gige/` based on their config symbols.
- Dependencies/integration: mirrors the Kconfig subtree layout.
- Risks/study notes: no logic beyond object-directory selection.
