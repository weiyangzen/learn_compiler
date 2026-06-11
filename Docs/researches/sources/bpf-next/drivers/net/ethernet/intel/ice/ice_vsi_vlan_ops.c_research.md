# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_ops.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_ops.c`
- Purpose: common dispatcher that initializes inner/outer VLAN op tables per VSI type and provides a compatibility accessor based on VLAN mode.
- Important symbols: `ops_unsupported` default table returning `-EOPNOTSUPP`; `ice_vsi_init_vlan_ops`; `ice_get_compat_vsi_vlan_ops`.
- Dependencies: PF/VF/SF-specific VLAN-op initializers and VLAN mode cache via `ice_is_dvm_ena`.
- Integration role: centralizes per-VSI-type VLAN API wiring. Callers that do not care about inner-vs-outer details can use `ice_get_compat_vsi_vlan_ops`.
- Risks: unsupported ops fail at runtime rather than compile time by design. `ice_get_compat_vsi_vlan_ops` hides DVM/SVM differences, which is useful but can obscure whether an operation is acting on inner or outer tagging.
- Study notes: this file is mostly dispatch/policy glue; real behavior lives in type-specific op initializers and `ice_vsi_vlan_lib.c`.
