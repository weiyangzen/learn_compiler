# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_config.h

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_config.h`
- Purpose: central firmware/driver ABI header for config RAM layouts, MSMC pool sizing, management command formats, queue IDs, FDB/VLAN entry formats, and SR1-specific configuration structures.
- Important symbols: `struct icssg_buffer_pool_cfg`, `struct icssg_flow_cfg`, `struct icssg_r30_cmd`, `struct mgmt_cmd`, `struct mgmt_cmd_rsp`, `struct prueth_vlan_tbl`, `struct prueth_fdb_slot`, and `struct icssg_sr1_config`.
- Configuration constants: defines EMAC vs switch MSMC sizing (`PRUETH_*_TOTAL_BUF_SIZE*`), firmware command types/headers, queue numbers for command/response/timestamp traffic, packet descriptor sizes/counts, and FDB flag bits like `ICSSG_FDB_ENTRY_P0_MEMBERSHIP` and `ICSSG_FDB_ENTRY_VALID`.
- Dependencies: depends on switch/FDB size macros from `icssg_switch_map.h` and Linux endian/packing conventions; consumed broadly by `icssg_config.c`, `icssg_prueth*.c`, and switchdev logic.
- Risks: ABI is extremely brittle because structure packing and offsets must match firmware expectations exactly; VLAN/PVID support is explicitly 8-bit (`only 256 VLANs are supported`), while Linux bridge/VLAN APIs can carry larger VIDs; SR1 and later revisions share names but not full semantics.
- Study notes: this file is the best map of host<->firmware contracts; the queue constants and FDB flag meanings explain most higher-level control paths elsewhere.
