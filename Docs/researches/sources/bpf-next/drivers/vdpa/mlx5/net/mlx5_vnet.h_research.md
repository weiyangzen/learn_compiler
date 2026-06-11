# Research: sources/bpf-next/drivers/vdpa/mlx5/net/mlx5_vnet.h

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/net/mlx5_vnet.h`
Network-specific mlx5 vDPA header: defines `struct mlx5_vdpa_net`, per-device fixed resources, IRQ pool entries, MAC/VLAN rule bookkeeping, and debugfs/counter helper prototypes. It complements `mlx5_vdpa.h` by holding the higher-level net driver state: `reslock`, steering tables, `event_cbs`, `cvq_ent`, IRQ pool, and UMEM sizing parameters. Study notes: `MLX5V_MACVLAN_SIZE`, `key2vid()`, and the conditional counter fields explain several data-structure choices in `mlx5_vnet.c`.
