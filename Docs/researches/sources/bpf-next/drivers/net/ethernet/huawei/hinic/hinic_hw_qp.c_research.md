# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.c

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.c`
- **Purpose:** Implements queue-pair runtime mechanics: SQ/RQ context construction, queue object initialization/cleanup, WQE preparation/read/write helpers, doorbell formatting, and receive-completion handling.
- **Key flow:** `hinic_init_sq()` / `hinic_init_rq()` attach WQs and IRQ/MSI-X metadata, allocate saved-SKB arrays, RQ CQEs, and PI DMA memory. Context builders `hinic_sq_prepare_ctxt()` / `hinic_rq_prepare_ctxt()` serialize WQ physical layout and producer/consumer state into firmware format.
- **Important symbols/config:** SQ/RQ page sizes and depths, RX buffer size index mapping, prefetch thresholds, doorbell layout (`SQ_DB_OFF`, `HINIC_SQ_DB_INFO_*`), and WQE size helpers.
- **Dependencies:** Uses common WQE definitions, WQ allocator APIs, SGE helpers, and IO-layer page-size/db-area setup.
- **Integration role:** This is the low-level datapath queue abstraction consumed by the actual netdev transmit/receive logic elsewhere, and by `hinic_hw_io.c` for FW context programming.
- **Risks:** RQ completion readiness depends on per-slot coherent CQEs and manual `RXDONE` clearing; missed ordering would break receive recycling. SQ/RQ saved-SKB arrays are vmalloc-backed and indexed by masked queue position, so queue wrap semantics matter.
- **Study notes:** Understand the split between “prepare WQE in CPU format”, “convert to big-endian”, and “write to WQ/doorbell”. For receive, pair `hinic_rq_prepare_wqe()` with `hinic_rq_read_wqe()` / `hinic_rq_put_wqe()`.
