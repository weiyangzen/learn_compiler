# Research: sources/bpf-next/include/linux/net/intel/iidc_rdma_ice.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/iidc_rdma_ice.h`
- Purpose: ICE-specific IIDC RDMA extensions for queue-set management, resets, QoS, and MSI-X/vector handling.
- Important symbols: `struct iidc_rdma_qset_params`, QoS structs, `struct iidc_rdma_priv_dev_info`, and functions like `ice_add_rdma_qset()`, `ice_rdma_request_reset()`, `ice_alloc_rdma_qvector()`.
- Dependencies/integration: extends the generic IIDC core device info with ICE-specific QoS state, `net_device`, MMIO base, DCB/DSCP mappings, and queue topology IDs.
- Risks/study notes: TEID, QS handles, vport IDs, and TC mappings are tightly coupled control-plane identifiers; mis-synchronization with firmware or LAN core would be hard to debug.
