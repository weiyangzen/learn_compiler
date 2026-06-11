# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_resource.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_resource.h`
Purpose: BAR resource-table schema and resource-type enum for vNIC devices.
Important symbols/configuration: magic/version constants for normal and management vNIC mappings, `enum vnic_res_type`, `struct vnic_resource_header`, `struct mgmt_barmap_hdr`, and `struct vnic_resource { type, bar, bar_offset, count; }`.
Dependencies/integration: parsed by `vnic_dev_discover_res()` to discover queue/CQ/interrupt/devcmd/control regions.
Risks: resource-type values are firmware ABI; sparse numbering (`SRIOV_INTR = 45`, admin resources at 49+) matters.
Study notes: this file explains why `vnic_dev_get_res()` sometimes strides by 128 bytes and sometimes returns a base resource directly.
