# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tc_lib.h

Source group: `group-002507-0be07b34f43f`
Grouped report: `Docs/researches/groups/group-002507-0be07b34f43f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tc_lib.h`
- Purpose: shared definitions for TC flower offload state and flags.
- Important symbols/configuration: `ICE_TC_FLWR_FIELD_*` bitmask defines the driver’s normalized match vocabulary; `struct ice_tc_flower_fltr` stores parsed headers, tunnel metadata, action, hardware rule IDs, and extack pointer; `struct ice_tc_flower_lyr_2_4_hdrs` is the compact L2/L3/L4 key/mask container; `ice_is_chnl_fltr()` and `ice_is_forward_action()` are small policy helpers.
- Dependencies: relies on ICE types such as `enum ice_sw_fwd_act_type`, `struct ice_vsi`, `ICE_CHNL_START_TC`, and kernel types from PFCP/GTP/network headers.
- Integration role: establishes the ABI between parsing code, action selection, ADQ/eswitch logic, and hardware programming code in `ice_tc_lib.c`.
- Risks: flag space is dense and positional; adding fields requires synchronized updates to lookup counting, rule filling, parsing, and validation; `tunnel_type` is a raw `u8`, so correctness depends on consistent enum use elsewhere.
- Study notes: use this header as the legend when reading `ice_tc_lib.c`; the field flags explain nearly every branch in rule counting/filling.
