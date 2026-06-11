# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_tx.h

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_tx.h`
- **Purpose:** TX descriptor/task ABI plus software TX queue metadata.
- **Important symbols/config:** Offload enums, SQ control/task bitfield macros, `struct hinic3_sq_wqe_desc`, `struct hinic3_sq_task`, `struct hinic3_sq_wqe_combo`, `struct hinic3_tx_info`, `struct hinic3_txq`.
- **Dependencies/integration:** Consumed directly by `hinic3_tx.c`; layout drives hardware descriptor writes.
- **Risks/study notes:** `HINIC3_COMPACT_WQEE_SKB_MAX_LEN` and `SQ_CTRL_MAX_PLDOFF` enforce hardware limits; callers must reject oversized compact/offload cases before ringing the doorbell.
