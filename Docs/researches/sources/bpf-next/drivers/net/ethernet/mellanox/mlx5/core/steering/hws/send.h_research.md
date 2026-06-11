# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.h

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.h`
- Purpose: public contract and wire-format definitions for the HWS send engine.
- Important symbols/configuration: `MAX_WQES_PER_RULE` bounds per-rule SQ footprint; enums define WQE opcode/opmod/GTA opcode constants; `mlx5hws_wqe_ctrl_seg`, `mlx5hws_wqe_gta_ctrl_seg`, and `mlx5hws_wqe_gta_data_seg_*` describe hardware-facing layout.
- Core state structs: `mlx5hws_send_ring_sq/cq`, `mlx5hws_send_ring_priv`, `mlx5hws_send_ring_dep_wqe`, `mlx5hws_completed_poll`, `mlx5hws_send_engine`, and the post/send attribute structs.
- Dependencies: relies on many opaque mlx5 core/HWS types (`mlx5_core_dev`, `mlx5hws_rule`, `mlx5hws_context`, `mlx5_uars_page`, CQ/WQ structs).
- Integration role: lets the rest of HWS queue work, test fullness/emptiness, generate deferred completions, and choose HW SQ posting versus FW generation.
- Risks: several helpers are purely arithmetic (`empty/full/inc_rule/dec_rule/gen_comp`) and assume callers serialize access and prevent completion ring overflow; `used_entries` counts logical rules, not raw WQEBBs.
