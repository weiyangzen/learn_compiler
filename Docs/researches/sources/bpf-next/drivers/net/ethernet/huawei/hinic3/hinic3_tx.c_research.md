# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_tx.c

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_tx.c`
- **Purpose:** TX queue allocation, skb DMA mapping, offload encoding, SQ WQE construction, transmit doorbells, completion polling, and flush-on-stop.
- **Important symbols/config:** `hinic3_tx_map_skb()`, `hinic3_tx_offload()`, `hinic3_tso()`, `hinic3_set_wqe_combo()`, `hinic3_prepare_sq_ctrl()`, `hinic3_send_one_skb()`, `hinic3_tx_poll()`.
- **Dependencies/integration:** Uses `hinic3_wq` allocation/accessors, SQ descriptor/task formats from `hinic3_tx.h`, CI read helpers from `hinic3_nic_io.h`, and Linux skb offload metadata. Completion path uses hardware CI written into the coherent CI table.
- **Risks/study notes:** Rollback on DMA-map failure manually restores `prod_idx` and `owner`; that path is correctness-critical. Only VXLAN UDP tunnel checksum offload is recognized; unsupported encapsulation falls back to software checksum. Queue-stop thresholds are adaptive and depend on accurate WQEBB accounting.
