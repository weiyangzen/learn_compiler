# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/Kconfig

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/Kconfig`
- Purpose: adds the mlx4 InfiniBand driver build option.
- Key symbols/deps: `CONFIG_MLX4_INFINIBAND` depends on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`; selects `NET_VENDOR_MELLANOX` and `MLX4_CORE`.
- Risks/study notes: the select/dependency pattern shows this driver is layered on the mlx4 core and expects IP networking support.
