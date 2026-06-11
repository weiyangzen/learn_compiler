# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw.h

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw.h`
- Purpose: Shared firmware-facing type and API declarations for mlx4 core.
- Important symbols/configuration: `struct mlx4_port_cap`, `mlx4_dev_cap`, `mlx4_func_cap`, `mlx4_func`, `mlx4_adapter`, `mlx4_init_hca_param`, `mlx4_mod_stat_cfg`; prototypes for capability queries, firmware lifecycle, ICM mapping, and command helpers.
- Dependencies: Pulls in `mlx4.h` and `icm.h`; types here are consumed by `fw.c`, EQ setup, and broader mlx4 core code.
- Integration role: Defines the in-memory representation of firmware-discovered capabilities and the function contract between higher-level driver code and the firmware command layer.
- Risks: These structs are not raw FW mailboxes, but they directly encode interpreted capability semantics. Changes here propagate widely across core, netdev, and SR-IOV code. Array sizing such as `port_cap[MLX4_MAX_PORTS + 1]` assumes 1-based port indexing used throughout mlx4.
- Study notes: Use this header as a map when reading `fw.c`; most large query functions exist to populate these structures.
