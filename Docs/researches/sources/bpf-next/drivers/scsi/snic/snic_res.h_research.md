# Research: sources/bpf-next/drivers/scsi/snic/snic_res.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_res.h`
- Purpose: inline builders for SNIC SCSI IO (`ICMND`) and task-management (`ITMF`) requests plus the WQ Ethernet descriptor posting helper.
- Important symbols/deps: `snic_icmnd_init`, `snic_itmf_init`, `snic_queue_wq_eth_desc`; depends on protocol structs from `snic_fwint.h` and descriptor helpers from `wq_enet_desc.h`.
- Risks/study notes: callers must provide bounded `cdb_len`, valid LUN bytes, and mapped SG/sense addresses; `snic_get_vnic_resources_size()` is declared here but not defined in the visible subset.
