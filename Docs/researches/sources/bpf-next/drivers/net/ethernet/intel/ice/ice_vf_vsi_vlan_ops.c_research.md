# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.c`
- Purpose: installs VF-specific VLAN-operation tables onto a VSI, adapting behavior for port VLAN, DVM vs SVM, and legacy VF offload capability levels.
- Important symbols: `ice_vf_vsi_init_vlan_ops`, `ice_vf_vsi_enable_port_vlan`, `ice_vf_vsi_disable_port_vlan`, and legacy-mode helpers `ice_vf_vsi_cfg_dvm_legacy_vlan_mode` / `ice_vf_vsi_cfg_svm_legacy_vlan_mode`.
- Dependencies: generic VLAN-lib functions from `ice_vsi_vlan_lib.c`, VLAN-mode detection from `ice_vlan_mode.h`, and PF flags such as `ICE_FLAG_VF_VLAN_PRUNING`.
- Integration role: this is the policy layer deciding which generic VLAN primitive a VF VSI is allowed to use. It reshapes the operation table instead of scattering mode checks at every call site.
- Risks: several ops become no-ops intentionally for compatibility, which can hide requested behavior from older VFs while still returning success. Port-VLAN mode forbids disabling RX filtering by replacing the op.
- Study notes: distinguish “capability plumbing” from “actual hardware change”: this file mostly swaps function pointers; the real VLAN/VSI context programming lives in `ice_vsi_vlan_lib.c`.
