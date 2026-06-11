# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.c`
- Purpose: concrete VLAN/VSI context manipulation library for add/remove filters, VLAN stripping/insertion, RX/TX filtering, and inner/outer port-VLAN programming.
- Important symbols: `ice_vsi_add_vlan`/`ice_vsi_del_vlan`; inner VLAN insertion/stripping helpers; `ice_vsi_ena_rx_vlan_filtering` / `ice_vsi_ena_tx_vlan_filtering`; outer-tag operations; `ice_vsi_set_inner_port_vlan`, `ice_vsi_set_outer_port_vlan`, and `ice_vsi_clear_port_vlan`.
- Dependencies: filter helpers (`ice_fltr_add_vlan`, `ice_fltr_remove_vlan`), VSI context updates via `ice_update_vsi`, VLAN-mode check `ice_is_dvm_ena`, and many AQ flag bitfields.
- Integration role: this file is the implementation beneath the op tables in `ice_vsi_vlan_ops.c` and `ice_vf_vsi_vlan_ops.c`. It is where policy turns into actual VSI context mutations and prune/filter state.
- Risks: several operations intentionally preserve or restore subsets of VLAN context; missing a field can cause subtle mode drift. Port-VLAN configuration saves/restores only selected VLAN-related fields. Some operations return success without changing hardware when a port VLAN is set.
- Study notes: separate three concerns while reading: prune filters (`num_vlan`, add/del), hardware descriptor behavior (strip/insert), and port-based VLAN mode (context save/restore plus forced pruning/insertion semantics).
