# Research: sources/bpf-next/drivers/scsi/fnic/vnic_resource.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_resource.h`
Purpose: enumerates vNIC BAR resource types and the discovery-table format read from hardware. Important symbols: `VNIC_RES_MAGIC`, `VNIC_RES_VERSION`, `enum vnic_res_type`, `struct vnic_resource_header`, and `struct vnic_resource`. Dependencies/integration: parsed by `vnic_dev_discover_res()` to locate queue, interrupt, devcmd, and other MMIO regions. Risks/study notes: this is another hardware ABI surface; only some resource types are actively consumed in visible code.
