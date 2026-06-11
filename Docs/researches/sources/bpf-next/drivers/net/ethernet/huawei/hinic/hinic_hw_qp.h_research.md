# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.h`
- **Purpose:** Declares QP/SQ/RQ runtime structs, queue size constants, offload helper APIs, and WQE/doorbell interfaces used by upper-layer Tx/Rx code.
- **Important symbols/config:** SQ doorbell field encoders, queue depth/page-size limits, RX buffer size enum/index mapping, and helpers for minimum TX WQE sizing.
- **Core types:** `struct hinic_sq`, `struct hinic_rq`, and `struct hinic_qp` encapsulate IRQ/MSI-X info, WQ backing, doorbell/CI pointers, saved skb arrays, CQE pointers, and debug hooks.
- **Dependencies/integration:** Shared by IO initialization and higher network datapath code that populates SQ/RQ WQEs.
- **Risks/study notes:** Buffer size constants are tied to firmware indices (`HINIC_RX_BUF_SZ_IDX` must track `HINIC_RX_BUF_SZ`). Struct fields like `dbg` are present but unused in this subset, so their lifecycle is outside the visible code.
