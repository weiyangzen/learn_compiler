# Research: sources/bpf-next/drivers/scsi/isci/remote_node_table.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/remote_node_table.h`
- Purpose: defines bitmap layout, sizing macros, node-count constants, and the `sci_remote_node_table` container.
- Important symbols/configuration: `SCU_STP_REMOTE_NODE_COUNT == 3`, `SCU_SSP_REMOTE_NODE_COUNT == 1`, `SCU_SATA_REMOTE_NODE_COUNT == 1`; `SCIC_SDS_REMOTE_NODE_SETS_PER_DWORD` and related macros determine array packing; `SCIC_SDS_REMOTE_NODE_TABLE_INVALID_INDEX` and `FULL_SLOT_VALUE` are the main sentinel values.
- Dependencies: includes `isci.h` for `u16/u32` and `SCI_MAX_REMOTE_DEVICES`.
- Integration role: ABI-like layout for the in-driver RNI allocator; consumers depend on the exact packing assumptions used by `remote_node_table.c`.
- Risks: comments and naming mix “bytes,” “DWORDs,” and “groups,” so it is easy to confuse nibble positions with byte offsets. Array sizes are compile-time fixed from `SCI_MAX_REMOTE_DEVICES`, while initialization only marks a runtime subset as valid.
- Study notes: this header is best read together with `remote_node_table.c`; the implementation reveals how the nibble/group abstractions map onto these macros.
