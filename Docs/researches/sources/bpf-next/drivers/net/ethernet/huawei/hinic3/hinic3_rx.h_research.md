# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rx.h

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rx.h`
- **Purpose:** RX ABI and software queue definitions.
- **Important symbols/config:** CQE bitfield extractors, `struct hinic3_rq_cqe`, `struct hinic3_rq_wqe`, `struct hinic3_rx_info`, `struct hinic3_rxq`, `struct hinic3_dyna_rxq_res`.
- **Dependencies/integration:** Shared by RX datapath and RX resource setup. `irq_cfg`, `dim`, and page-pool fields show linkage to interrupt moderation and recycling subsystems.
- **Risks/study notes:** CQE layout is hardware-facing and fixed-width; field masks must match firmware exactly.
