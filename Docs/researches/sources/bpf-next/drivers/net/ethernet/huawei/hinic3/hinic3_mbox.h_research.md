# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_mbox.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_mbox.h`
Defines mailbox wire-format helpers, transport state structs, DMA message queue structs, and send/receive API declarations. Key symbols are `MBOX_MSG_HEADER_*`, `struct hinic3_msg_desc`, `struct hinic3_mbox`, `enum mbox_event_state`, and the send APIs. It is the protocol/state contract shared by mailbox transport and mgmt handling. Study note: header bit macros are the canonical source for message segmentation semantics.
