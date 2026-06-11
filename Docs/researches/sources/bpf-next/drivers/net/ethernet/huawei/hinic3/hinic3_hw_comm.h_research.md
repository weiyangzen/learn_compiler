# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_comm.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hw_comm.h`
Declares the common hardware/firmware control APIs and `struct hinic3_interrupt_info`. The main configuration knob is `HINIC3_WQ_PAGE_SIZE_ORDER`, plus per-interrupt moderation fields in the struct. It integrates upper layers with mailbox-based control operations. Study note: most call sites pass partially-filled `hinic3_interrupt_info`, so read `hinic3_set_interrupt_cfg` before assuming field semantics.
