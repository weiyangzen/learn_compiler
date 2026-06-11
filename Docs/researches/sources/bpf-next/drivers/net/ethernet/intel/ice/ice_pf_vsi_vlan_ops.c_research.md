# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_pf_vsi_vlan_ops.c

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_pf_vsi_vlan_ops.c`
- Purpose: initializes per-VSI VLAN operation function pointers for PF-owned VSIs based on single-VLAN vs double-VLAN mode.
- Important symbols: `ice_pf_vsi_init_vlan_ops`.
- Dependencies/configuration: depends on `ice_is_dvm_ena(&vsi->back->hw)` and operation implementations declared elsewhere such as `ice_vsi_add_vlan`, `ice_vsi_ena_outer_stripping`, `ice_vsi_ena_inner_insertion`, and RX filtering helpers.
- Integration role: small policy shim that binds a `struct ice_vsi` to the correct inner- or outer-VLAN method table during setup.
- Risks: only one of `outer_vlan_ops` or `inner_vlan_ops` is initialized in each branch, so stale function pointers in the other struct could matter if callers misuse the wrong ops set; no NULL guards for `vsi` or `vsi->back`.
- Study notes: add/delete/filtering callbacks are shared across modes; only stripping/insertion target changes with DVM enablement.
