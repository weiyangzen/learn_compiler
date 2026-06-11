# Research: sources/bpf-next/drivers/scsi/isci/remote_node_table.c

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/remote_node_table.c`
- Purpose: manages allocation/release of SCU remote-node indices, including grouped allocation for STP devices that need three consecutive entries.
- Important symbols: `sci_remote_node_table_initialize()` seeds availability bitmaps; `sci_remote_node_table_allocate_remote_node()` dispatches between single-node and triple-node allocation; release mirrors that with `sci_remote_node_table_release_remote_node_index()`.
- Data structure shape: `available_remote_nodes` stores 3-node groups in 4-bit nibbles; `remote_node_groups[0..2]` are secondary bitmaps indexing groups with 1, 2, or 3 free entries for faster search.
- Dependencies: relies on constants from `remote_node_table.h`, especially `SCU_STP_REMOTE_NODE_COUNT`, `SCU_SSP_REMOTE_NODE_COUNT`, `SCIC_SDS_REMOTE_NODE_TABLE_FULL_SLOT_VALUE`, and sizing macros.
- Integration role: provides the allocator feeding `remote_node_index` values later consumed by `remote_node_context` and request task contexts.
- Risks: arithmetic is compact and easy to misread. `slot_normalized = (...) * sizeof(u32)` is effectively using `4` as a nibble-width constant, which is correct here but semantically opaque. No locking appears in this file, so external serialization is required. `BUG_ON` guards make bad indices fatal.
- Study notes: group-table index `0/1/2` means “slot with 1/2/3 free RNIs,” not protocol type. Single-node allocation degrades from group 0 to 2; triple allocation only uses fully free groups.
