# Research: sources/bpf-next/drivers/net/ethernet/mellanox/Kconfig

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/Kconfig`
- Purpose: top-level Kconfig menu gate for Mellanox Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_MELLANOX` defaults to `y`, depends on `PCI || I2C`, and conditionally includes `mlx4`, `mlx5`, `mlxsw`, `mlxfw`, and `mlxbf_gige` subtrees.
- Dependencies/integration: purely build/config plumbing; it does not enable any specific driver by itself.
- Risks/study notes: saying `N` here only hides the subtree questions; actual build selection still happens in the sourced child Kconfig files.
