# Research: sources/bpf-next/drivers/scsi/snic/vnic_resource.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_resource.h`
- Purpose: defines the firmware/hardware resource directory format used to discover vNIC sub-resources.
- Important symbols: `VNIC_RES_MAGIC`, `VNIC_RES_VERSION`; `enum vnic_res_type` names resource classes such as `RES_TYPE_WQ`, `RES_TYPE_CQ`, `RES_TYPE_INTR_CTRL`, `RES_TYPE_DEVCMD`, `RES_TYPE_DEVCMD2`; `struct vnic_resource_header` and `struct vnic_resource` describe directory entries.
- Dependencies: pure header-level ABI description; no code dependencies except fixed-width kernel integer types assumed from includers.
- Integration role: resource lookup code such as `svnic_dev_get_res()` in other files likely indexes MMIO bars and offsets using these enums and structs.
- Risks: enum values are ABI-significant; reserved/deprecated slots imply compatibility constraints, so reordering would break hardware/firmware agreement.
- Study notes: `bar`, `bar_offset`, and `count` indicate this is a table-driven MMIO discovery mechanism rather than hardcoded register addresses.
