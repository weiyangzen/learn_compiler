# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_flows.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_flows.c`
- Core MCAM/ntuple/VLAN/DMAC flow engine. It allocates MCAM entries, translates ethtool flow specs into `npc_install_flow_req`, tracks installed rules in software, and manages special default entries for unicast/VLAN/VF VLAN behavior.
- Important symbols: `struct otx2_flow`, `otx2_alloc_mcam_entries()`, `otx2_mcam_entry_init()`, `otx2_add_flow()`, `otx2_remove_flow()`, `otx2_enable_rxvlan()`, `otx2_dmacflt_reinstall_flows()`.
- Dependencies: NPC/NIX/NPA mailbox protocols, ethtool flow-spec ABI, `sort()`, DCB hooks for PFC/BPID updates, and DMAC-filter mailbox wrappers.
- Integration role: feeds both ethtool ntuple operations and driver-internal default flow programming; it is also the bridge between software rule locations and hardware MCAM/DMAC resources.
- Risks: `otx2_mcam_pfl_info_get()` caches profile info in a function-static variable shared across all devices, so mixed-profile systems would reuse the first result. DMAC-filter installation paths call `otx2_dmacflt_add()` without checking the return value, so software rule state can diverge from hardware state. PFC cleanup in `otx2_remove_flow()` passes `flow_spec.ring_cookie` back as a queue index, even though ring cookies may encode more than a raw queue number.
- Study notes: CN20K adds keyword-width handling via `otx2_get_kw_type()`. The code supports two parallel rule spaces: MCAM ntuple entries and CGX/RPM DMAC filter slots, with DMAC rules offset after `flow_cfg->max_flows`.
