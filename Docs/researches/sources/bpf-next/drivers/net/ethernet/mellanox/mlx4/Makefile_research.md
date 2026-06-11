# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/Makefile

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/Makefile`
- Purpose: object list for mlx4 core and Ethernet modules.
- Important symbols/configuration: `mlx4_core-y` aggregates core transport/resource/error files; `mlx4_en-y` aggregates Ethernet datapath/control files; `en_dcb_nl.o` is added only with `CONFIG_MLX4_EN_DCB`.
- Dependencies/integration: shows that Ethernet support builds on top of the shared `mlx4_core.o`.
- Risks/study notes: build composition makes `cmd.o`, `cq.o`, `alloc.o`, `catas.o`, and `crdump.o` core infrastructure shared across mlx4 consumers.
