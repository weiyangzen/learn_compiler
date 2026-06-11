# Research: sources/bpf-next/drivers/scsi/snic/vnic_dev.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_dev.c`
- Purpose: vNIC device abstraction: BAR resource discovery, descriptor-ring allocation, devcmd2 transport, cached notify/stats/fw-info buffers, device open/init/enable/disable, and link-state reads.
- Important symbols/deps: `struct vnic_dev`, `vnic_dev_discover_res`, `_svnic_dev_cmd2`, `svnic_dev_alloc_desc_ring`, `svnic_dev_notify_set`, `svnic_dev_alloc_discover`, `svnic_dev_cmd_init`; depends on BAR resource headers, DMA-coherent rings, devcmd enums/structs, WQ support, and MMIO accessors.
- Risks/study notes: resource discovery is tightly coupled to the BAR header ABI and fixed resource types/strides; devcmd2 uses polling with `udelay()` for completions; this file owns much of the binary/ABI-sensitive plumbing for SNIC.
