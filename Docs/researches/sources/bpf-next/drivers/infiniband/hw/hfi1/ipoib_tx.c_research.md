# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_tx.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_tx.c`
- Purpose: implements HFI1 IPoIB transmit queueing, SDMA descriptor construction, completion handling, flow steering, and backpressure.
- Important symbols:
  - Circular-buffer helpers `CIRC_ADD/NEXT/PREV`, `hfi1_txreq_from_idx()`, and counters `sent_txreqs`/`complete_txreqs` define TX ring ownership.
  - Queue flow control uses `hfi1_ipoib_ring_hwat()/lwat()`, `hfi1_ipoib_stop_txq()/wake_txq()`, and atomic flags `ring_full`, `stops`, `no_desc`.
  - TX completion path: SDMA callback `hfi1_ipoib_sdma_complete()` marks `tx->complete`; NAPI poll `hfi1_ipoib_poll_tx_ring()` frees skbs and advances the ring.
  - Descriptor building is split into `hfi1_ipoib_build_ib_tx_headers()`, `hfi1_ipoib_build_ulp_payload()`, and `hfi1_ipoib_build_tx_desc()`.
  - Send path `hfi1_ipoib_send()` validates MTU, derives flow (`sl_to_sc`, queue mapping, entropy), and chooses single-submit vs list batching based on `netdev_xmit_more()`.
  - Resource lifetime is owned by `hfi1_ipoib_txreq_init()/deinit()`, which allocate per-TXQ rings, per-entry SDMA headers, `iowait`, and TX NAPI.
- Dependencies: pulls in SDMA, verbs, tracepoints, `ipoib.h`; heavily uses HFI1 hardware helpers like `sdma_send_txreq()`, `create_pbc()`, `hfi1_make_ib_hdr()`, `sdma_select_engine_sc()`, `iowait_*()`.
- Integration role: core data plane for HFI1 IPoIB transmit. It bridges Linux skb queues to Omni-Path packet headers and SDMA engines, and exposes timeout diagnostics via `hfi1_ipoib_tx_timeout()`.
- Risks:
  - Concurrency is subtle: head/tail and completion flags rely on `smp_load_acquire()/smp_store_release()`.
  - Queue-stop logic depends on fixed TX ring size while `tx_queue_len` can change at runtime; code explicitly caps thresholds, but this remains a maintenance-sensitive area.
  - Error handling often converts hard failures into `NETDEV_TX_OK` after dropping/freeing skb; debugging real carrier issues relies on stats and tracepoints.
  - `hfi1_ipoib_napi_tx_disable()` drains rings after `napi_disable()`, so shutdown ordering matters if completions are still arriving.
- Study notes: follow the three layers separately: skb-to-header construction, ring accounting, and SDMA backpressure (`sleep/wakeup/flush_txq`). The flow-switch path is also important because SDMA engine selection is cached per TXQ.
