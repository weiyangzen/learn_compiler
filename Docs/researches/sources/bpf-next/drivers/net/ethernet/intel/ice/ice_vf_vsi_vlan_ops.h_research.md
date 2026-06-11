# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.h`
- Purpose: declarations for VF VSI VLAN-op setup helpers.
- Important symbols: legacy mode configuration helpers are always declared; `ice_vf_vsi_init_vlan_ops` / enable/disable port-VLAN helpers are compiled out to empty inlines without `CONFIG_PCI_IOV`.
- Dependencies: `ice_vsi_vlan_ops.h` and forward declaration of `struct ice_vsi`.
- Integration role: narrow interface for VF-specific VLAN op table initialization.
- Risks: behavior differs by build config; callers relying on side effects must already be inside VF-capable code.
- Study notes: this header is tiny because the interesting behavior is in op-table composition, not in exposed types.
