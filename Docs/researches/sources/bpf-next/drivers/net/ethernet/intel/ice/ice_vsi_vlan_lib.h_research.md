# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.h`
- Purpose: declarations for concrete VLAN/VSI context operations and the small saved-state struct `ice_vsi_vlan_info`.
- Important symbols: `struct ice_vsi_vlan_info` stores saved `sw_flags2`, `inner_vlan_flags`, and `outer_vlan_flags`; API covers filter ops, strip/insert ops, per-direction filtering, and port-VLAN routines.
- Dependencies: `ice_vlan.h` and forward declaration of `struct ice_vsi`.
- Integration role: shared implementation surface for PF/VF/SF VLAN-op tables.
- Risks: the saved-state struct is intentionally minimal; readers should verify which VSI context fields are preserved across port-VLAN mode transitions.
- Study notes: this header is the checklist of low-level primitives available to op-table composition layers.
