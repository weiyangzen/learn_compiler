# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef10_sriov.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef10_sriov.c`
- Purpose: full EF10 SR-IOV and virtual-switching implementation, including vport/vswitch/vadaptor lifecycle, VF MAC/VLAN administration, privilege masks, and VF link-state management.
- Key symbols: helper RPC wrappers like `efx_ef10_vswitch_alloc()`, `efx_ef10_vport_alloc()`, `efx_ef10_evb_port_assign()`; lifecycle entry points `efx_ef10_vswitching_probe_*`, `restore_*`, `remove_*`; SR-IOV hooks `efx_ef10_sriov_configure/init/fini`; administrative setters `efx_ef10_sriov_set_vf_mac()`, `set_vf_vlan()`, `set_vf_spoofchk()`, `set_vf_link_state()`, `get_vf_config()`.
- Dependencies: heavily depends on MCDI command definitions, `struct efx_ef10_nic_data`, `struct ef10_vf`, PCI SR-IOV helpers, netdev lifecycle functions, filter-table hooks, and VF-side `efx_nic` handles.
- Integration role: provides PF control-plane behavior for EF10 VFs and virtual switching; used from netdev SR-IOV ndo hooks and NIC-type callbacks.
- Risks: state restoration is complex and partially transactional; VLAN/MAC updates temporarily tear down VF datapath pieces and can leave a VF requiring reset if restore fails; assigned VFs are treated specially, so cleanup and disable semantics differ depending on guest attachment.
- Study notes: the important split is between host-created switching objects (`vswitch`, `vport`, `vadaptor`) and PCI SR-IOV state. Failure paths often restore in reverse order; reading `set_vf_vlan()` is the clearest example.
