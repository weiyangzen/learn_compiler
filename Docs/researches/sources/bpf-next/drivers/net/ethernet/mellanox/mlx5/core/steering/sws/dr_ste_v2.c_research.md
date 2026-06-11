# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.c

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.c`
- Purpose: defines the steering context for STE format v2 by reusing nearly all v1 logic.
- Important symbols: `ste_ctx_v2`, `mlx5dr_ste_get_ctx_v2()`.
- Dependencies: includes `dr_ste_v1.h` and `dr_ste_v2.h`; consumes v1 builders/action setters and the v2 modify-field array.
- Integration role: version-selection shim. It swaps only the modify-header field map and action capability bitmap while keeping v1 build/action functions.
- Risks: behavior is intentionally shared with v1, so any hidden hardware format differences must already be abstracted by reused helpers; `actions_caps` drops `DR_STE_CTX_ACTION_CAP_POP_MDFY` relative to v1, which changes action-packing outcomes.
- Study notes: the main delta from v1 is not code flow but configuration: modify-field numbering and supported action combinations.
