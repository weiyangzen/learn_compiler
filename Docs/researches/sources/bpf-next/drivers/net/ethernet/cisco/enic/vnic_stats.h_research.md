# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_stats.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_stats.h`
Purpose: firmware statistics dump schema.
Important symbols/configuration: `struct vnic_tx_stats`, `struct vnic_rx_stats`, `struct vnic_stats`; mostly monotonically increasing 64-bit counters plus reserved space.
Dependencies/integration: `vnic_dev_stats_dump()` allocates/fills this structure via `CMD_STATS_DUMP`.
Risks: host code must treat it as DMA-filled firmware ABI; reserved fields suggest versioning room.
Study notes: this is separate from software-maintained per-queue stats visible in ENIC RX/TX code.
