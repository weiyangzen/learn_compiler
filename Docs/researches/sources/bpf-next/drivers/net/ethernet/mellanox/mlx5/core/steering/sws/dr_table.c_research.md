# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_table.c

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_table.c`
- Purpose: manages software-owned steering tables, their anchor hash tables, and miss-action wiring.
- Important symbols: `mlx5dr_table_create()`, `mlx5dr_table_destroy()`, `mlx5dr_table_set_miss_action()`, `dr_table_init_nic()`, `dr_table_set_miss_action_nic()`, `dr_table_create_sw_owned_tbl()`.
- Dependencies: uses `dr_types.h` core structs plus lower-level ICM/HTBL helpers (`mlx5dr_ste_htbl_alloc`, `mlx5dr_ste_htbl_init_and_postsend`, `mlx5dr_icm_pool_get_chunk_icm_addr`) and FW command wrappers (`mlx5dr_cmd_create_flow_table`, `mlx5dr_cmd_destroy_flow_table`).
- Integration role: this is the table lifecycle layer between the domain and matcher/rule layers. It allocates per-direction anchor STE tables and creates the corresponding firmware flow table object with software-owner ICM roots.
- Risks: all create/destroy paths are refcount-sensitive; FDB uses both RX and TX anchors and must clean up asymmetrically on partial failure; miss-action updates mutate hardware first, then swap refcounts; locking is coarse domain-wide across RX/TX.
- Study notes: `default_icm_addr` is the key state carried through init and miss updates; SW-owned tables always create a level at `max_ft_level - 1` here.
