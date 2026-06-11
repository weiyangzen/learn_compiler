# Research: sources/bpf-next/include/linux/net/intel/iidc_rdma_idpf.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/iidc_rdma_idpf.h`
- Purpose: IDPF-specific IIDC RDMA interface for vport devices, control, reset, VC messaging, and mapped memory exposure.
- Important symbols: `struct iidc_rdma_vport_dev_info`, vport auxiliary device/driver wrappers, `enum iidc_function_type`, `struct iidc_rdma_lan_mapped_mem_region`, IDPF helper functions.
- Dependencies/integration: layered on the auxiliary bus; relates per-vport RDMA consumers to both a vport auxiliary device and a core auxiliary device.
- Risks/study notes: little-endian fields in `iidc_rdma_lan_mapped_mem_region` and `num_memory_regions` make firmware/shared-memory ABI handling explicit. `__always_unused` on reset type hints some backends intentionally ignore parts of the generic API.
