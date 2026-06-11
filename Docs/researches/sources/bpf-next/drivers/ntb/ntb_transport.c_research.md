# Research: sources/bpf-next/drivers/ntb/ntb_transport.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/ntb_transport.c`
- **Purpose:** Software queue-pair transport built on NTB MWs, doorbells, scratchpads, optional DMA engines, and optional MSI. It creates a bus (`ntb_transport`) for higher-level NTB clients and exposes queue APIs for send/receive.
- **Important symbols/config:** `struct ntb_transport_ctx` owns MWs, QPs, bus-facing client devices, and link work. `struct ntb_transport_qp` models one queue pair with TX/RX rings, handlers, DMA channels, MSI descriptors, stats, and offload thread state. Module params control MW cap, MTU, client count, DMA threshold/use, MSI use, and TX memcpy offload.
- **Dependencies:** Uses NTB core ops extensively (`mw_set_trans`, spads, doorbells, link events), DMAEngine APIs, debugfs, workqueues/tasklets, and optionally the NTB MSI helper (`CONFIG_NTB_MSI`).
- **Integration role:** This is the main generic NTB data plane. `ntb_transport_probe()` sizes MW/QP resources, optionally reserves one MW/doorbell bit for MSI, maps outbound MWs, initializes per-QP structures, sets NTB context callbacks, enables the link, and then coordinates a scratchpad-based capability handshake in `ntb_transport_link_work()`.
- **Risks:** Concurrency is dense: tasklets, delayed work, IRQs, DMA callbacks, and a TX offload kthread all touch QP state. Correctness depends on ring metadata in shared MW memory (`struct ntb_rx_info`, `struct ntb_payload_header`) and on ordering barriers before doorbell/MSI notification. There is duplicated accounting in RX/TX async paths (`qp->rx_async++` and `qp->tx_async++` occur both in submitters and wrappers), so stats are not obviously “operations completed”.
- **Study notes:** Start with the handshake path: `ntb_transport_link_work()`, `ntb_set_mw()`, `ntb_transport_setup_qp_mw()`, `ntb_qp_link_work()`. Then read the data path: `ntb_transport_tx_enqueue()` -> `ntb_process_tx()` -> `ntb_async_tx()` and `ntb_transport_rxc_db()` -> `ntb_process_rxc()`. MSI support is layered on top via scratchpad-published descriptors.
