# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.c

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.c`
- Purpose: main software-steering STE v1 implementation. It encodes match entries, action entries, action packing/order rules, and lookup-builder functions into hardware bitfields for Mellanox/NVIDIA mlx5 steering.
- Important symbols: `dr_ste_v1_action_modify_field_arr` maps software modify-header fields to v1 HW field IDs and bit ranges; `dr_ste_v1_set_actions_tx()` / `dr_ste_v1_set_actions_rx()` are the central action schedulers; `dr_ste_v1_init()`, `dr_ste_v1_set_hit_addr()`, `dr_ste_v1_set_miss_addr()`, `dr_ste_v1_prepare_for_postsend()` manage STE formatting and posting quirks; many `dr_ste_v1_build_*_init()` functions define lookup builders and tag encoders; `ste_ctx_v1` exports the full ops table.
- Dependencies: relies heavily on `MLX5_SET/GET`, `MLX5_ADDR_OF`, field-layout structs from `mlx5_ifc_dr_ste_v1.h` and `mlx5_ifc_dr.h`, shared types from `dr_types.h`, and helper macros/functions declared elsewhere such as `DR_STE_SET_TAG`, `mlx5dr_ste_conv_bit_to_byte_mask()`, `dr_ste_calc_flex_parser_offset()`, `mlx5dr_domain_get_vport_cap()`, pattern/arg managers.
- Integration role: this is the canonical backend for steering-format v1 and also supplies most builders reused by v2/v3 contexts. `mlx5dr_ste_get_ctx_v1()` returns the ops table consumed by higher-level matcher/rule/action code.
- Risks: action packing is stateful and capability-dependent (`allow_modify_hdr`, `allow_encap`, `allow_ctr`); several builders mutate input masks/specs by zeroing consumed fields, so caller ownership matters; many size/offset fields are converted from bytes to 2-byte words; range STEs rely on the mask/tag swap workaround in `prepare_for_postsend()`; source GVMI resolution can fail on missing peer/vport metadata.
- Study notes: the file splits cleanly into four areas: field/action encoding, RX/TX action composition, decap/modify-header helper construction, and match-tag builders. The `ste_ctx_v1` initializer is the fastest summary of supported matchers/actions.
