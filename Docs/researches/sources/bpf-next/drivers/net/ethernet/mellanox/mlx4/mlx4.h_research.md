# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mlx4.h

Source group: `group-002551-339d17455b76`
Grouped report: `Docs/researches/groups/group-002551-339d17455b76_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mlx4.h`
- Purpose: internal core header defining `mlx4_core` private state, resource tables, firmware/command channel structures, multicast/steering data structures, constants, and prototypes shared across mlx4 core compilation units.
- Important symbols/configuration: driver IDs/version macros, MGM sizing constants (`MLX4_DEFAULT_MGM_LOG_ENTRY_SIZE`, `MLX4_MAX_QP_PER_MGM`), resource enums (`mlx4_resource`, `mlx4_res_tracker_free_type`), command-channel structs (`mlx4_vhcr`, `mlx4_vhcr_cmd`, `mlx4_cmd_info`), core private object `struct mlx4_priv`, table structs (`mlx4_mr_table`, `mlx4_eq_table`, `mlx4_qp_table`, `mlx4_mcg_table`), steering structs (`mlx4_promisc_qp`, `mlx4_steer_index`, `mlx4_steer`), and port metadata `struct mlx4_port_info`.
- Dependencies: Linux core types plus Mellanox public headers under `linux/mlx4/*`; includes `fw_qos.h`; declares interfaces implemented across the driver for command wrappers, table management, steering, sense, resource tracking, counters, bonding, and zone allocation.
- Integration role: this is the ABI for the driver’s internal compilation units. `main.c` and `mcg.c` both rely heavily on `mlx4_priv`, capability/layout constants, mailbox helpers, table ownership, and exported prototypes declared here.
- Risks: many structures mirror firmware/hardware layouts and depend on packing, endianness, and exact bit definitions; `mlx4_priv` is large and cross-cutting, so state ownership is spread across subsystems; macro reuse of names like `mlx4_err`/`mlx4_info` means include context matters.
- Study notes: use this as the map for field ownership. For this subset, focus on `struct mlx4_priv`, `struct mlx4_mgm`, `struct mlx4_mcg_table`, `struct mlx4_port_info`, and the command/resource prototypes referenced from `main.c`/`mcg.c`.
