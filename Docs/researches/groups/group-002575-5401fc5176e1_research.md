## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.c`
- Purpose: main software-steering STE v1 implementation. It encodes match entries, action entries, action packing/order rules, and lookup-builder functions into hardware bitfields for Mellanox/NVIDIA mlx5 steering.
- Important symbols: `dr_ste_v1_action_modify_field_arr` maps software modify-header fields to v1 HW field IDs and bit ranges; `dr_ste_v1_set_actions_tx()` / `dr_ste_v1_set_actions_rx()` are the central action schedulers; `dr_ste_v1_init()`, `dr_ste_v1_set_hit_addr()`, `dr_ste_v1_set_miss_addr()`, `dr_ste_v1_prepare_for_postsend()` manage STE formatting and posting quirks; many `dr_ste_v1_build_*_init()` functions define lookup builders and tag encoders; `ste_ctx_v1` exports the full ops table.
- Dependencies: relies heavily on `MLX5_SET/GET`, `MLX5_ADDR_OF`, field-layout structs from `mlx5_ifc_dr_ste_v1.h` and `mlx5_ifc_dr.h`, shared types from `dr_types.h`, and helper macros/functions declared elsewhere such as `DR_STE_SET_TAG`, `mlx5dr_ste_conv_bit_to_byte_mask()`, `dr_ste_calc_flex_parser_offset()`, `mlx5dr_domain_get_vport_cap()`, pattern/arg managers.
- Integration role: this is the canonical backend for steering-format v1 and also supplies most builders reused by v2/v3 contexts. `mlx5dr_ste_get_ctx_v1()` returns the ops table consumed by higher-level matcher/rule/action code.
- Risks: action packing is stateful and capability-dependent (`allow_modify_hdr`, `allow_encap`, `allow_ctr`); several builders mutate input masks/specs by zeroing consumed fields, so caller ownership matters; many size/offset fields are converted from bytes to 2-byte words; range STEs rely on the mask/tag swap workaround in `prepare_for_postsend()`; source GVMI resolution can fail on missing peer/vport metadata.
- Study notes: the file splits cleanly into four areas: field/action encoding, RX/TX action composition, decap/modify-header helper construction, and match-tag builders. The `ste_ctx_v1` initializer is the fastest summary of supported matchers/actions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v1.h`
- Purpose: public v1 STE declarations and constants for the v1 backend.
- Important symbols: `DR_STE_DECAP_L3_ACTION_NUM`, `DR_STE_L2_HDR_MAX_SZ`, `DR_STE_CALC_DFNR_TYPE`; enums for entry formats, lookup types, header anchors, action sizes, insert-pointer attributes, action opcodes, modify-field HW IDs, and ASO context type.
- Dependencies: includes `dr_types.h` and `dr_ste.h`; exposes prototypes implemented in `dr_ste_v1.c`.
- Integration role: defines the ABI-like constants shared by the v1 implementation and reused by later versions; higher layers call the declared helpers through direct use or via `mlx5dr_ste_ctx`.
- Risks: lookup/action constants are hardware-contract values, so accidental renumbering would silently corrupt encoding. `DR_STE_CALC_DFNR_TYPE()` depends on exact enum naming conventions.
- Study notes: this header is the compact map for understanding the magic numbers used throughout `dr_ste_v1.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.c`
- Purpose: defines the steering context for STE format v2 by reusing nearly all v1 logic.
- Important symbols: `ste_ctx_v2`, `mlx5dr_ste_get_ctx_v2()`.
- Dependencies: includes `dr_ste_v1.h` and `dr_ste_v2.h`; consumes v1 builders/action setters and the v2 modify-field array.
- Integration role: version-selection shim. It swaps only the modify-header field map and action capability bitmap while keeping v1 build/action functions.
- Risks: behavior is intentionally shared with v1, so any hidden hardware format differences must already be abstracted by reused helpers; `actions_caps` drops `DR_STE_CTX_ACTION_CAP_POP_MDFY` relative to v1, which changes action-packing outcomes.
- Study notes: the main delta from v1 is not code flow but configuration: modify-field numbering and supported action combinations.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.h`
- Purpose: declares v2 modify-header destination field IDs and the corresponding software-to-hardware mapping table.
- Important symbols: `DR_STE_V2_ACTION_MDFY_FLD_*` constants and `dr_ste_v2_action_modify_field_arr[]`.
- Dependencies: requires `struct mlx5dr_ste_action_modify_field` and software field enums from included upstream headers via translation units that include it.
- Integration role: consumed by `ste_ctx_v2` and `ste_ctx_v3` to translate modify-header actions into the correct v2/v3 hardware field encoding.
- Risks: register field IDs differ from v1 in the `REGISTER_*` region (`0x90..0x95` instead of v1’s `0x8c..0x91` layout). Using the wrong table would misdirect metadata writes.
- Study notes: functionally mirrors the v1 array, so comparison against `dr_ste_v1_action_modify_field_arr` quickly reveals hardware numbering changes.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v3.c`
- Purpose: defines a v3 steering context that reuses v1 builders/control logic but swaps in v3 action bitfield layouts for encapsulation, VLAN edits, header insert/remove, and decap-L3 action-list encoding.
- Important symbols: `dr_ste_v3_set_encap()`, `dr_ste_v3_set_push_vlan()`, `dr_ste_v3_set_pop_vlan()`, `dr_ste_v3_set_encap_l3()`, `dr_ste_v3_set_rx_decap()`, `dr_ste_v3_set_insert_hdr()`, `dr_ste_v3_set_remove_hdr()`, `dr_ste_v3_set_action_decap_l3_list()`, `ste_ctx_v3`.
- Dependencies: includes `dr_ste_v1.h` and `dr_ste_v2.h`; uses v3 field-layout structs from `mlx5_ifc_dr.h` indirectly through macros.
- Integration role: mixed-version backend. Matching, lookup builders, and most action composition remain v1-derived; only the wire layout of certain action records is updated for v3 hardware.
- Risks: only selected actions were version-specialized, so compatibility depends on unchanged semantics elsewhere; the decap-L3 list logic duplicates v1 logic and must stay aligned except for structure names; `ste_ctx_v3` still uses the v2 modify-field table.
- Study notes: easiest way to read this file is as a delta against v1: all custom functions are thin wrappers around alternate `*_v3` bitfield structs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_table.c`
- Purpose: manages software-owned steering tables, their anchor hash tables, and miss-action wiring.
- Important symbols: `mlx5dr_table_create()`, `mlx5dr_table_destroy()`, `mlx5dr_table_set_miss_action()`, `dr_table_init_nic()`, `dr_table_set_miss_action_nic()`, `dr_table_create_sw_owned_tbl()`.
- Dependencies: uses `dr_types.h` core structs plus lower-level ICM/HTBL helpers (`mlx5dr_ste_htbl_alloc`, `mlx5dr_ste_htbl_init_and_postsend`, `mlx5dr_icm_pool_get_chunk_icm_addr`) and FW command wrappers (`mlx5dr_cmd_create_flow_table`, `mlx5dr_cmd_destroy_flow_table`).
- Integration role: this is the table lifecycle layer between the domain and matcher/rule layers. It allocates per-direction anchor STE tables and creates the corresponding firmware flow table object with software-owner ICM roots.
- Risks: all create/destroy paths are refcount-sensitive; FDB uses both RX and TX anchors and must clean up asymmetrically on partial failure; miss-action updates mutate hardware first, then swap refcounts; locking is coarse domain-wide across RX/TX.
- Study notes: `default_icm_addr` is the key state carried through init and miss updates; SW-owned tables always create a level at `max_ft_level - 1` here.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_types.h`
- Purpose: central internal type and helper header for mlx5 software steering.
- Important symbols: global limits (`DR_RULE_MAX_STES`, `DR_ACTION_MAX_STES`, `DR_STE_SIZE`); capability bits (`enum mlx5dr_ste_ctx_action_cap`); action/type enums; all match parameter structs (`mlx5dr_match_spec`, `misc*`); core objects (`mlx5dr_domain`, `mlx5dr_table`, `mlx5dr_matcher`, `mlx5dr_rule`, `mlx5dr_action`, `mlx5dr_ste_htbl`, `mlx5dr_ste_build`); command capability struct `mlx5dr_cmd_caps`; many internal API declarations.
- Dependencies: pulls in Linux mlx5 headers, flow-steering core headers, and debug support. Most other SW steering files depend on this header.
- Integration role: shared contract tying together builders, action encoders, table/matcher/rule objects, memory pools, firmware command wrappers, and send-ring infrastructure.
- Risks: the structs encode ownership and lifetime rules but use plain counters/inline helpers in several places; match-building code elsewhere mutates these match structs after consuming fields; the header mixes public-ish internal APIs with layout-critical constants, so changes have broad blast radius.
- Study notes: for repository study, this file is the architecture map. Reading `mlx5dr_domain`, `mlx5dr_table`, `mlx5dr_matcher`, `mlx5dr_rule`, and `mlx5dr_action` in sequence gives the full object model.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.c`
- Purpose: bridges Linux flow steering (`fs_*`) to the mlx5dr software-steering backend.
- Important symbols: `mlx5_cmd_dr_create_flow_table()`, `mlx5_cmd_dr_destroy_flow_table()`, `mlx5_cmd_dr_create_flow_group()`, `mlx5_cmd_dr_create_fte()`, `mlx5_cmd_dr_update_fte()`, packet reformat / modify-header allocators, `mlx5_flow_cmds_dr`.
- Dependencies: uses both flow-steering core types (`mlx5_flow_table`, `fs_fte`, `mlx5_flow_rule`, namespace ops) and mlx5dr APIs (`mlx5dr_table_create`, `mlx5dr_matcher_create`, `mlx5dr_rule_create`, `mlx5dr_action_create_*`). Falls back to firmware commands for FW-owned terminal tables.
- Integration role: this is the main adaptation layer that translates FS actions and destinations into ordered `mlx5dr_action` arrays, manages temporary action ownership, and exposes the DR backend through `struct mlx5_flow_cmds`.
- Risks: action ordering is strict and encoded manually; multi-destination handling uses temporary `term_actions` plus a synthetic multi-dest table action; some combinations are explicitly unsupported; update path is create-new-then-delete-old, so partial failure handling matters; transient actions must be destroyed in reverse order to respect dependencies.
- Study notes: `mlx5_cmd_dr_create_fte()` is the critical function. It documents supported action ordering and shows exactly how kernel flow actions map into DR actions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.h`
- Purpose: lightweight bridge header holding DR-side wrappers embedded in flow-steering objects.
- Important symbols: `mlx5_fs_dr_action`, `mlx5_fs_dr_rule`, `mlx5_fs_dr_domain`, `mlx5_fs_dr_matcher`, `mlx5_fs_dr_table`; feature-gated declarations for `mlx5_fs_dr_is_supported()`, `mlx5_fs_dr_action_get_pkt_reformat_id()`, `mlx5_fs_cmd_get_dr_cmds()`.
- Dependencies: includes `mlx5dr.h`; compile-time behavior depends on `CONFIG_MLX5_SW_STEERING`.
- Integration role: provides the small attachment points used by generic flow-steering code to store mlx5dr objects inside broader FS objects.
- Risks: when software steering is disabled, stubbed inline functions return unsupported/null; callers must respect that configuration split.
- Study notes: the file is intentionally minimal; the most important detail is that `mlx5_fs_dr_rule` owns only the actions created by `fs_dr`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr.h`
- Purpose: hardware interface layout header defining steering entry and action bitfield structs for generic DR and v3 action formats.
- Important symbols: `MLX5DR_STE_LU_TYPE_DONT_CARE`; many `struct mlx5_ifc_*_bits` layouts for STE headers, match formats, flex parsers, modify/copy/set actions, ASO action, and v3 header insert/remove actions; `MLX5DR_ASO_FLOW_METER_NUM_PER_OBJ`.
- Dependencies: consumed through `MLX5_SET/GET/ADDR_OF` macros in steering code; no function bodies here.
- Integration role: ABI source of truth for hardware field packing. Higher-level steering code writes raw bytes by naming these fields.
- Risks: field widths/order are hardware contracts; mismatches break device programming silently. This file mixes older generic steering layouts and v3-specific action layouts, so callers must choose the correct struct name.
- Study notes: useful as the bit-level reference when reading `dr_ste_v1.c`/`dr_ste_v3.c`; the struct names usually mirror the helper that writes them.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr_ste_v1.h`
- Purpose: v1-specific hardware bitfield layout header for steering entries and actions.
- Important symbols: `MLX5_MODIFY_HEADER_V1_QW_OFFSET`; `mlx5_ifc_ste_*_v1_bits` structs for single/double actions, match STEs, range STEs, and many v1 match-tag layouts.
- Dependencies: paired directly with `dr_ste_v1.c` through `MLX5_SET/GET/ADDR_OF`.
- Integration role: defines the exact wire format for v1 encode/decode helpers, including the special combined control/action/match entry structures.
- Risks: several closely related layouts differ only slightly (`remove_header_v1` vs `remove_header_size_v1`, `match_bwc_v1` vs `mask_and_match_v1` vs `match_ranges_v1`), so using the wrong struct macro would corrupt offsets.
- Study notes: `mlx5_ifc_ste_match_bwc_v1_bits` and `mlx5_ifc_ste_mask_and_match_v1_bits` explain why `prepare_for_postsend()` swaps tag and mask for common send utilities.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5dr.h`
- Purpose: public-ish internal API header for mlx5dr domain/table/matcher/rule/action lifecycle and buddy allocator support.
- Important symbols: opaque forward declarations; enums `mlx5dr_domain_type`, `mlx5dr_domain_sync_flags`, `mlx5dr_action_reformat_type`; `mlx5dr_match_parameters`; action-destination wrapper `mlx5dr_action_dest`; creation/destruction APIs for domains, tables, matchers, rules, and actions; `mlx5dr_is_supported()`; buddy allocator structs/APIs.
- Dependencies: used by `fs_dr.*` and other steering code as the external interface to the mlx5dr subsystem.
- Integration role: this header is the subsystem boundary. Callers outside `sws` mostly interact through these opaque APIs instead of `dr_types.h`.
- Risks: `mlx5dr_is_supported()` hard-codes support gating on RoCE and SW-owner capabilities, including a steering-format upper bound for `sw_owner_v2`; consumers must not bypass these checks.
- Study notes: compare this file with `dr_types.h`: `mlx5dr.h` is the narrow API surface, while `dr_types.h` exposes internal mechanics.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/transobj.c`
- Purpose: core transport-object command wrappers plus hairpin queue creation/pairing helpers.
- Important symbols: alloc/create/modify/destroy/query wrappers for transport domain, RQ, SQ, TIR, TIS, RQT; hairpin helpers `mlx5_core_hairpin_create()`, `mlx5_core_hairpin_destroy()`, `mlx5_core_hairpin_clear_dead_peer()`.
- Dependencies: relies on mlx5 command mailbox macros (`MLX5_SET/GET`, `MLX5_ADDR_OF`) and command executors (`mlx5_cmd_exec*`), plus device capability queries such as `MLX5_CAP_GEN(..., vhca_id)`.
- Integration role: low-level command layer for transport objects used elsewhere in the driver; hairpin code composes ordinary RQ/SQ objects into paired cross-device queue paths.
- Risks: hairpin setup is multi-step and rollback-heavy; pairing failures require unwinding both SQ and RQ state transitions; many destroy paths ignore return values; direct command construction is sensitive to exact object states.
- Study notes: the command-wrapper portion is repetitive and straightforward; the more interesting logic is the hairpin lifecycle, especially the RST->RDY transitions and dead-peer cleanup.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/uar.c`
- Purpose: manages UAR allocation/free and BlueFlame register allocation on top of device command UAR objects.
- Important symbols: `mlx5_get_uars_page()`, `mlx5_put_uars_page()`, `mlx5_alloc_bfreg()`, `mlx5_free_bfreg()`, internal `alloc_uars_page()`, `alloc_bfreg()`, `up_rel_func()`.
- Dependencies: uses mlx5 command wrappers for UAR alloc/free, device capabilities (`uar_4k`, `num_of_uars_per_page`, `log_bf_reg_size`), kernel bitmap/list/kref/ioremap helpers, and `mdev->priv.bfregs` state.
- Integration role: provides the mapped UAR/BF resources required by other mlx5 datapath/control-path components that ring doorbells or use BlueFlame writes.
- Risks: bitmap/list bookkeeping is split between WC and regular mappings and between fast-path/non-fast-path BF registers; lifetime is kref-based and tied to list membership; WC allocation falls back to regular mapping only for `-EAGAIN`.
- Study notes: the key abstractions are “UAR page” and per-page BF register pools. `map_offset()` and `addr_to_dbi_in_syspage()` are the essential address arithmetic helpers.
