# Research: sources/bpf-next/drivers/scsi/fnic/vnic_nic.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_nic.h`
Purpose: helper for building the NIC configuration word sent to firmware/hardware. Important symbols: bit masks/shifts for RSS, TSO IPID split, and ingress VLAN stripping; inline `vnic_set_nic_cfg()` packs a `u32` configuration value. Dependencies/integration: likely feeds `CMD_NIC_CFG` in control-plane code not shown here. Risks/study notes: helper only packs bits and does no policy validation; study alongside firmware docs to understand which combinations are legal.
