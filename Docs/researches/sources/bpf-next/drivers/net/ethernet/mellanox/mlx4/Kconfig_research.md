# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/Kconfig

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/Kconfig`
- Purpose: configuration surface for the mlx4 core and Ethernet driver.
- Important symbols/configuration: `MLX4_EN` is the visible Ethernet tristate; `MLX4_CORE` is a hidden tristate selected by `MLX4_EN`; optional `MLX4_EN_DCB`, `MLX4_DEBUG`, and `MLX4_CORE_GEN2` extend behavior.
- Dependencies/integration: `MLX4_EN` depends on `PCI`, `NETDEVICES`, `ETHERNET`, `INET`, and `PTP_1588_CLOCK_OPTIONAL`; `MLX4_CORE` selects `AUXILIARY_BUS` and `NET_DEVLINK`.
- Risks/study notes: debug and legacy-gen2 support are on by default when visible, so resulting binaries may include broader compatibility and logging than a minimal build.
