# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_l2.c

Source group: `group-002618-ce53437fafb0`
Grouped report: `Docs/researches/groups/group-002618-ce53437fafb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_l2.c`
- Purpose: core Ethernet/L2 control-plane implementation. It allocates queue bookkeeping, translates queues to firmware CIDs, starts/stops vports and RX/TX queues, manages RSS and filters, exposes stats/coalescing helpers, and publishes the `qed_eth_ops` table.
- Important symbols/configuration:
  - Local bookkeeping: `struct qed_l2_info` with per-qzone usage bitmaps protected by `mutex lock`.
  - Queue/CID mapping: `qed_eth_queue_to_cid()`, `_qed_eth_queue_to_cid()`, `qed_eth_queue_cid_release()`.
  - Vport lifecycle: `qed_sp_eth_vport_start()`, `qed_sp_vport_update()`, `qed_sp_vport_stop()`, plus higher-level wrappers `qed_start_vport()` / `qed_stop_vport()`.
  - Queue lifecycle: `qed_eth_rxq_start_ramrod()`, `qed_eth_txq_start_ramrod()`, `qed_eth_rx_queue_stop()`, `qed_eth_tx_queue_stop()`.
  - Filtering/statistics: unicast/multicast filter builders, RSS config, aRFS/GFT programming, `qed_get_vport_stats()`, `qed_reset_vport_stats()`, queue coalescing readers.
  - Exported ops table: `qed_eth_ops_pass` returned by `qed_get_eth_ops()`.
- Dependencies:
  - Built on QED SPQ, context, VF/PF mediation, tunnel, DCB/PTP, and register/PTT helpers.
  - Relies on many firmware ramrod structs and queue/vport translation helpers (`qed_fw_vport`, `qed_fw_l2_queue`, `qed_fw_rss_eng`).
  - Integrates with Linux DMA/PTT access for producer setup and stats reads.
- Integration role:
  - This is the Ethernet personality backend that higher layers call through `struct qed_eth_ops`.
  - It hides PF/VF differences: many public entry points route to PF ramrods or VF-to-PF mailbox helpers depending on `IS_PF()/IS_VF()`.
  - Multi-hwfn/CMT distribution is handled here for RSS tables and queue placement.
- Risks:
  - `qed_l2_alloc()` has multi-step allocations; failure paths in this function itself do not clean earlier allocations inline.
  - Queue ID usage accounting is bitmap-based and must stay paired with CID lifetime; leaks or double-frees would corrupt queue-zone allocation.
  - RSS and filter programming depend on relative-to-absolute ID translation; wrong engine assignment in CMT/VF cases would misroute traffic.
  - Stats access mixes PF direct memory reads and VF-provided addresses; bad mailbox state would surface as incorrect counters.
- Study notes:
  - The file is easiest to read top-down as: local resource bookkeeping, queue/vport ramrods, filter programming, stats/coalescing, then high-level `qed_eth_ops`.
  - Many helpers are “policy translators” from driver-facing params to firmware structs rather than algorithmic code.
