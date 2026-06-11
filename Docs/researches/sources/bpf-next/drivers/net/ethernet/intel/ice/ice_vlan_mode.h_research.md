# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan_mode.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan_mode.h`
- Purpose: public interface for VLAN mode queries and initialization-time configuration.
- Important symbols: `ice_is_dvm_ena`, `ice_set_vlan_mode`, `ice_post_pkg_dwnld_vlan_mode_cfg`.
- Dependencies: forward declaration of `struct ice_hw`.
- Integration role: lets other subsystems gate behavior on cached DVM state without knowing AQ/package details.
- Risks: callers must understand `ice_is_dvm_ena` is a cached runtime property, not a capability query.
- Study notes: treat this as the top-level switch that determines whether inner or outer VLAN ops are the “compatible” path.
