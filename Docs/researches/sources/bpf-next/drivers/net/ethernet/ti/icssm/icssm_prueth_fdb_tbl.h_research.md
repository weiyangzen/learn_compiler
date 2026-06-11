# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_fdb_tbl.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_fdb_tbl.h`
- Defines the memory-mapped forwarding database layout used in switch mode: index buckets, MAC entries, STP state bytes, flood flags, and a simple host/PRU lock area.
- Important symbols: `struct fdb_index_tbl_entry`, `struct fdb_mac_tbl_entry`, and `struct fdb_tbl` describe the firmware-visible table organization in shared RAM.
- Dependencies: uses constants from `icssm_prueth.h` / `icssm_switch.h` such as `FDB_*_MAX_ENTRIES` and Ethernet sizes.
- Integration role: consumed by `icssm_prueth_switch.c` and `icssm_switchdev.c` to interpret shared RAM as a hash-indexed FDB owned jointly by Linux and PRU firmware.
- Risks/study notes: bitfields in `fdb_mac_tbl_entry` and `fdb_flood_config` are compiler-layout-sensitive in pure C terms, but here Linux only accesses them through the same build; the real ABI-critical part is the total struct size comments.
