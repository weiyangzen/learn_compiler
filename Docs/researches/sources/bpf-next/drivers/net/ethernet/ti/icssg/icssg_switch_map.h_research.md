# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switch_map.h

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switch_map.h`
- Purpose: firmware/shared-memory map header for ICSSG switch/host ABI: FDB sizes, link-speed encodings, shared RAM offsets, packet-descriptor regions, timestamp control blocks, TAS/preemption areas, flow-ID offsets, PA stats offsets, and mailbox/config locations.
- Important symbols: descriptor base offsets like `PORT_DESC0_HI`, timing offsets like `TIMESYNC_FW_WC_CYCLECOUNT_OFFSET`, config offsets like `PSI_L_REGULAR_FLOW_ID_BASE_OFFSET`, `MGR_R30_CMD_OFFSET`, and PA stat constants such as `FW_RTU_PKT_DROP`.
- Dependencies: consumed by config, stats, timestamp, and main-driver code.
- Integration role: this is the firmware memory-map definition that makes the rest of the driver possible; many writes in `icssg_config.c` and `icssg_prueth.c` are raw accesses into these offsets.
- Risks: comments already note some values must track firmware bucket sizing because they affect FDB aging; any firmware ABI drift here would silently corrupt behavior; VLAN table comments mention 4096 VIDs while the driver only uses 256.
- Study notes: this file is the quickest way to decode what a given DRAM/SHRAM offset in the driver represents.
