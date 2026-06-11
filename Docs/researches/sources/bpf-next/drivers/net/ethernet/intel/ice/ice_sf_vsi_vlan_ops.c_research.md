# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sf_vsi_vlan_ops.c

Source group: `group-002505-42d29453a316`
Grouped report: `Docs/researches/groups/group-002505-42d29453a316_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sf_vsi_vlan_ops.c`
- Purpose: initializes VLAN operation callbacks for subfunction VSIs.
- Important symbols/configuration:
  - `ice_sf_vsi_init_vlan_ops` selects `outer_vlan_ops` when DVM is enabled, otherwise `inner_vlan_ops`.
  - Installs only two callbacks: `add_vlan = ice_vsi_add_vlan`, `del_vlan = ice_vsi_del_vlan`.
- Dependencies:
  - VLAN op structs/helpers from `ice_vsi_vlan_ops.h`, `ice_vsi_vlan_lib.h`, VLAN mode detection from `ice_vlan_mode.h`, core `ice_vsi`.
- Integration role:
  - Provides the SF-specific VLAN hook setup so subfunction VSIs reuse the standard VLAN add/remove implementation while targeting the correct inner/outer VLAN plane.
- Risks:
  - Only add/delete hooks are assigned here; this assumes remaining VLAN behavior is either unused or initialized elsewhere.
  - Behavior changes with DVM mode, so replay/debugging VLAN issues requires knowing current hardware VLAN mode.
- Study notes:
  - This is a thin policy wrapper, not a VLAN implementation file.
