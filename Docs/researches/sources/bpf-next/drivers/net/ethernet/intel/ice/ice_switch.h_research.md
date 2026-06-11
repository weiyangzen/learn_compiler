# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_switch.h

Source group: `group-002506-6aa950810a33`
Grouped report: `Docs/researches/groups/group-002506-6aa950810a33_research.md`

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
