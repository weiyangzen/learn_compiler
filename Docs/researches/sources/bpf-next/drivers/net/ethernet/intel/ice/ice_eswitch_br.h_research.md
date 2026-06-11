# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch_br.h

Source group: `group-002497-030b403fd6f0`
Grouped report: `Docs/researches/groups/group-002497-030b403fd6f0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch_br.h`
- Purpose: defines the bridge-offload data structures shared by `ice_eswitch_br.c` and the rest of the eswitch code.
- Important symbols/config:
  - `struct ice_esw_br_fdb_entry`, `struct ice_esw_br_flow`, `struct ice_esw_br_port`, `struct ice_esw_br`, and `struct ice_esw_br_offloads` are the core state holders.
  - Flag enums encode user-added FDB entries and bridge VLAN-filtering state.
  - Helper macros (`ice_nb_to_br_offloads`, `ice_work_to_br_offloads`, `ice_work_to_fdb_work`) simplify notifier/workqueue container recovery.
  - `ice_eswitch_br_is_vid_valid()` treats VID `1` as a special non-offloaded trunk/untagged case.
- Dependencies: `linux/rhashtable.h`, `linux/workqueue.h`, and ICE/netdevice types from other headers.
- Integration role: provides the schema for bridge/FDB/VLAN state managed by `ice_eswitch_br.c`.
- Risks:
  - VLAN semantics are intentionally non-obvious because `VID 1` is overloaded for bridge untagged behavior.
  - `ice_esw_br_port` stores both `vsi_idx` and `repr_id`; callers must keep them in sync with representor/VSI updates.
- Study notes: this file is the structural map for the bridge module; read it before the implementation to understand how xarrays, hash tables, and periodic work relate.
