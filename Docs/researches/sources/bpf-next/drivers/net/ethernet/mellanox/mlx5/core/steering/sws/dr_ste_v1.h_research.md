# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.h`
- Purpose: public v1 STE declarations and constants for the v1 backend.
- Important symbols: `DR_STE_DECAP_L3_ACTION_NUM`, `DR_STE_L2_HDR_MAX_SZ`, `DR_STE_CALC_DFNR_TYPE`; enums for entry formats, lookup types, header anchors, action sizes, insert-pointer attributes, action opcodes, modify-field HW IDs, and ASO context type.
- Dependencies: includes `dr_types.h` and `dr_ste.h`; exposes prototypes implemented in `dr_ste_v1.c`.
- Integration role: defines the ABI-like constants shared by the v1 implementation and reused by later versions; higher layers call the declared helpers through direct use or via `mlx5dr_ste_ctx`.
- Risks: lookup/action constants are hardware-contract values, so accidental renumbering would silently corrupt encoding. `DR_STE_CALC_DFNR_TYPE()` depends on exact enum naming conventions.
- Study notes: this header is the compact map for understanding the magic numbers used throughout `dr_ste_v1.c`.
