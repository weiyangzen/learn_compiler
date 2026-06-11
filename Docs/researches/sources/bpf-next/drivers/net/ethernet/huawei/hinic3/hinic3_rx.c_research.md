# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rx.c

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rx.c`
- **Purpose:** RX queue allocation, page-pool backed buffer management, CQE/WQE wiring, NAPI receive path, checksum/VLAN/LRO handling.
- **Important symbols/config:** `HINIC3_RX_HDR_SIZE`, `HINIC3_RX_BUFFER_WRITE`, `rq_associate_cqes()`, `hinic3_rx_fill_buffers()`, `recv_one_pkt()`, `hinic3_rx_poll()`. Uses page fragments for receive buffers and copies only small headers into the linear area.
- **Dependencies/integration:** Consumes `struct hinic3_io_queue`/RQ WQ pages from NIC I/O code, CQE/WQE formats from `hinic3_rx.h`, page-pool APIs, GRO, VLAN helpers, and doorbell writes from `hinic3_nic_io.h`.
- **Risks/study notes:** Buffer refill logic depends on `delta`, `next_to_update`, and `next_to_alloc` staying coherent. LRO throttling uses `num_wqe` vs `lro_replenish_thld`; mis-sizing can starve replenishment. Stats fields are initialized but not updated in the visible fast path.
