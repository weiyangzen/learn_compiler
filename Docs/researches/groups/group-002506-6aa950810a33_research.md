## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_switch.c`

Purpose: implements the Intel ICE switch-control layer around firmware AdminQ commands, VSI lifecycle, switch rules, recipe/profile management, and software bookkeeping for normal and advanced filters. A large visible portion is the packet-template machinery used to synthesize dummy packets for advanced rule programming.

Important symbols/configuration:
- Dummy packet infrastructure:
  - `dummy_eth_header`, `ice_dummy_pkt_offsets`, `ice_dummy_pkt_profile`, `ICE_PKT_PROFILE(...)`.
  - Many static packet templates/offset maps for VLAN, QinQ, GRE/NVGRE, VXLAN/Geneve-like UDP tunnels, GTP-C/U, PFCP, PPPoE, L2TPv3, IPv4/IPv6, TCP/UDP.
  - `ice_dummy_pkt_profiles[]` maps bitmask capabilities (`ICE_PKT_*`) to a template profile.
  - `ice_find_dummy_packet`, `ice_dummy_packet_add_vlan`, `ice_fill_adv_dummy_packet`, `ice_fill_adv_packet_tun`, `ice_fill_adv_packet_vlan` convert lookup descriptors into a concrete wire-image for firmware rules.
- VSI management:
  - AQ wrappers: `ice_aq_add_vsi`, `ice_aq_free_vsi`, `ice_aq_update_vsi`, plus `ice_add_vsi`, `ice_free_vsi`, `ice_update_vsi`.
  - Local cache helpers: `ice_is_vsi_valid`, `ice_get_hw_vsi_num`, `ice_get_vsi_ctx`, `ice_clear_vsi_ctx`, `ice_clear_all_vsi_ctx`.
  - `ice_cfg_rdma_fltr` toggles per-VSI RDMA packet-engine filtering by updating only queue-option sections.
- Switch config / port discovery:
  - `ice_aq_get_sw_cfg`, `ice_get_initial_sw_cfg`, `ice_init_port_info`.
- Basic switch rule programming:
  - `ice_fill_sw_info`, `ice_fill_sw_rule`, `ice_aq_sw_rules`.
  - Filter add/remove entrypoints: `ice_add_mac`, `ice_remove_mac`, `ice_add_vlan`, `ice_remove_vlan`, `ice_add_eth_mac`, `ice_remove_eth_mac`, `ice_cfg_dflt_vsi`, promisc helpers.
  - VSI-list support: `ice_aq_alloc_free_vsi_list`, `ice_create_vsi_list_rule`, `ice_update_vsi_list_rule`, `ice_remove_vsi_list_rule`, `ice_create_vsi_list_map`.
- Recipe/profile infrastructure:
  - Global bitmaps `recipe_to_profile` and `profile_to_recipe`.
  - AQ wrappers: `ice_aq_add_recipe`, `ice_aq_get_recipe`, `ice_aq_map_recipe_to_profile`, `ice_aq_get_recipe_to_profile`.
  - Resource ops: `ice_alloc_recipe`, `ice_free_recipe_res`, `ice_release_recipe_res`, `ice_subscribe_recipe`.
  - Matching/building: `ice_find_recp`, `ice_fill_valid_words`, `ice_fill_fv_word_index`, `ice_find_free_recp_res_idx`, `ice_calc_recp_cnt`, `ice_add_sw_recipe`, `ice_add_adv_recipe`.
  - Firmware resync/reuse: `ice_init_chk_recipe_reuse_support`, `ice_get_recp_to_prof_map`, `ice_get_recp_frm_fw`.
- Protocol mapping:
  - `ice_prot_ext[]` maps per-protocol header words to byte offsets.
  - `ice_prot_id_tbl[]` maps software protocol enums to hardware protocol IDs; `ice_change_proto_id_to_dvm` patches outer VLAN ID semantics for DVM mode.
- Advanced rule path:
  - Metadata helpers `ice_rule_add_*_metadata`.
  - `ice_add_adv_rule`, `ice_rem_adv_rule`, `ice_rem_adv_rule_by_id`.
  - Advanced filter bookkeeping uses `struct ice_adv_fltr_mgmt_list_entry` and can upgrade single-VSI rules into shared VSI-list rules.

Dependencies and integration role:
- Depends heavily on `ice_common`/AdminQ types and helpers via included headers, especially `ice_hw`, `ice_switch_info`, AQ descriptors/opcodes, protocol/header structs, bitmaps, list/mutex helpers, and port/tunnel/profile helpers such as `ice_get_sw_fv_list`, `ice_find_prot_off`, `ice_get_sw_fv_bitmap`, `ice_init_prof_result_bm`, `ice_get_open_tunnel_port`, `ice_acquire_change_lock`.
- Integrates between driver-visible filter/VSI operations and firmware-facing rule/recipe resources.
- Uses Linux kernel allocation and synchronization primitives (`devm_kcalloc`, `devm_kzalloc`, `kzalloc`, `mutex`, bitmaps, linked lists), so lifetime is split between device-managed allocations and per-call temporary heap objects.

Risks / sharp edges visible here:
- Complexity is high around VSI-list sharing and refcounts. `ref_cnt`, `vsi_count`, and rule updates/removals must stay consistent or shared list teardown can corrupt rule ownership.
- The code mixes `devm_` allocations for persistent bookkeeping with plain `kzalloc/kfree` for transient objects; wrong lifetime assumptions would be easy to introduce in follow-on edits.
- Advanced recipe reuse/resubscription is firmware-version dependent (`hw->recp_reuse`), so behavior differs by NVM version.
- Dummy-packet/template correctness is ABI-sensitive: header lengths, offsets, VLAN insertion, tunnel port patching, and mask application must match firmware parser expectations exactly.
- Recipe chaining/result-index allocation is constrained by profile-compatible result bitmaps; failure paths can be subtle (`-ENOSPC`, `-E2BIG`, reuse rollback).
- Some rule matching is based on raw `memcmp` over lookup unions (`ice_find_rule_entry`, `ice_find_adv_rule_entry`), so callers must ensure unused union bytes are zeroed exactly as the header comments require.

Study notes:
- The file is easier to read as four subsystems: VSI/AQ wrappers, basic switch filters, recipe/profile engine, advanced-rule dummy-packet engine.
- `ice_fill_sw_rule` is the core encoder for “basic” MAC/VLAN/ethertype/default/promisc rules.
- `ice_add_adv_rule` is the advanced-rule top-level flow: derive recipe from lookup masks, find/create recipe, build dummy packet, program firmware rule, then add software bookkeeping.
- `ice_get_recp_frm_fw` matters for understanding how software reconstructs recipe metadata from firmware when reuse is enabled.
- `ice_replay_vsi_all_fltr` and replay list helpers show how state is expected to survive/reset around reinitialization.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_switch.h`

Purpose: public switch-layer header defining the driver-facing API and core data structures for VSI contexts, basic/advanced filter descriptions, recipe bookkeeping, VSI-list bookkeeping, promiscuous configuration, and switch-rule helper sizing macros.

Important symbols/configuration:
- Constants/macros:
  - `ICE_SW_CFG_MAX_BUF_LEN`, `DUMMY_ETH_HDR_LEN`.
  - Filter-direction bits: `ICE_FLTR_RX`, `ICE_FLTR_TX`, `ICE_FLTR_TX_ONLY`.
  - Special IDs: `ICE_VSI_INVAL_ID`, `ICE_INVAL_Q_HANDLE`, invalid large-action / marker / counter IDs.
  - Switch profile IDs for GTP/PFCP-related hardware profiles.
  - Rule buffer sizing helpers: `ICE_SW_RULE_VSI_LIST_SIZE`, `ICE_SW_RULE_RX_TX_HDR_SIZE`, `ICE_SW_RULE_RX_TX_ETH_HDR_SIZE`, `ICE_SW_RULE_RX_TX_NO_HDR_SIZE`, `ICE_SW_RULE_LG_ACT_SIZE`.
- Key enums:
  - `enum ice_sw_lkup_type` defines hardware recipe IDs for basic lookup classes; values are ABI-relevant.
  - `enum ice_src_id` identifies whether a rule source is VSI, queue, or local port.
  - `enum ice_promisc_flags` defines the bitmask API for promisc programming.
- Core structs:
  - `struct ice_vsi_ctx`: cached VSI firmware state plus scheduler/queue context pointers.
  - `struct ice_fltr_info`: basic filter descriptor for MAC/VLAN/ethertype/default/promisc rules; note the unionized lookup data and bitfield `fwd_id`.
  - `struct ice_adv_lkup_elem`: advanced lookup unit containing header values and masks for a protocol type.
  - `struct ice_sw_act_ctrl` and `struct ice_adv_rule_info`: action and metadata for advanced rules, including tunnel type, VLAN TPID, priority, pass-L2 flags, source VSI, and optional LAN/LB action flag override.
  - `struct ice_sw_recipe`: software recipe model, including extraction words/masks, hardware FV indexes, associated recipe bitmap, result indexes, linked rule lists, and cached lookup extensions.
  - `struct ice_vsi_list_map_info`, `struct ice_fltr_mgmt_list_entry`, `struct ice_adv_fltr_mgmt_list_entry`: software bookkeeping for shared VSI lists and installed rules.
- API surface:
  - VSI ops, switch config, resource counters/sharing, MAC/VLAN/ethertype/default/promisc filter APIs, advanced rule APIs, replay helpers, recipe AQ helpers, and recipe-reuse initialization.

Dependencies and integration role:
- Includes `ice_common.h`, so this header is coupled to shared hardware/firmware definitions such as `ice_hw`, `ice_aqc_*`, `ice_fv_word`, `ice_prot_lkup_ext`, `ice_sw_tunnel_type`, `ice_sw_fwd_act_type`, traffic-class constants, and protocol/header enums.
- Acts as the main contract between the switch implementation and the rest of the ICE driver: callers populate `ice_fltr_info` / `ice_adv_rule_info`, invoke the exported APIs, and rely on this layer for firmware rule creation plus software bookkeeping.

Risks / sharp edges visible here:
- `enum ice_sw_lkup_type` values are hardware-specific, so edits are compatibility-sensitive.
- `struct ice_fltr_info::l_data` must be zero-initialized before use; the comment explicitly warns that matching may depend on unused bytes being zero.
- `fwd_id` uses overlapping bitfields of different semantic types (`q_id`, `hw_vsi_id`, `vsi_list_id`); misuse is easy if the action type is not tracked carefully.
- `ice_sw_recipe` mixes install-time composition state (`ext_words`, `fv_idx`, `fv_list`) with runtime bookkeeping (`filt_rules`, `res_idxs`, `lkup_exts`), so consumers need to distinguish transient vs persistent fields.

Study notes:
- Read this header first to understand the taxonomy: basic filters use `ice_fltr_info`, advanced filters use `ice_adv_lkup_elem[] + ice_adv_rule_info`.
- The split between “lookup type” (`ice_sw_lkup_type`) and “protocol type” (`enum ice_protocol_type`, from another header) is central: the former indexes simple rule classes, the latter describes header segments used by advanced recipes.
- The replay and recipe AQ prototypes reveal which parts of `ice_switch.c` are considered public integration points versus internal helpers.
