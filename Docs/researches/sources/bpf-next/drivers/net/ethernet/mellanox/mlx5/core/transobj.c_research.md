# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/transobj.c

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/transobj.c`
- Purpose: core transport-object command wrappers plus hairpin queue creation/pairing helpers.
- Important symbols: alloc/create/modify/destroy/query wrappers for transport domain, RQ, SQ, TIR, TIS, RQT; hairpin helpers `mlx5_core_hairpin_create()`, `mlx5_core_hairpin_destroy()`, `mlx5_core_hairpin_clear_dead_peer()`.
- Dependencies: relies on mlx5 command mailbox macros (`MLX5_SET/GET`, `MLX5_ADDR_OF`) and command executors (`mlx5_cmd_exec*`), plus device capability queries such as `MLX5_CAP_GEN(..., vhca_id)`.
- Integration role: low-level command layer for transport objects used elsewhere in the driver; hairpin code composes ordinary RQ/SQ objects into paired cross-device queue paths.
- Risks: hairpin setup is multi-step and rollback-heavy; pairing failures require unwinding both SQ and RQ state transitions; many destroy paths ignore return values; direct command construction is sensitive to exact object states.
- Study notes: the command-wrapper portion is repetitive and straightforward; the more interesting logic is the hairpin lifecycle, especially the RST->RDY transitions and dead-peer cleanup.
