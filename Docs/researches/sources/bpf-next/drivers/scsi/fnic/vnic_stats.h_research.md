# Research: sources/bpf-next/drivers/scsi/fnic/vnic_stats.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_stats.h`
Purpose: firmware statistics layout for generic vNIC Tx/Rx counters. Important symbols: `struct vnic_tx_stats`, `struct vnic_rx_stats`, and wrapper `struct vnic_stats`. Dependencies/integration: used by `vnic_dev_stats_dump()` in `vnic_dev.c`; distinct from the much richer FNIC software stats printed by `fnic_get_stats_data()`. Risks/study notes: pure ABI/data-layout header; reserved space suggests forward/backward compatibility padding.
