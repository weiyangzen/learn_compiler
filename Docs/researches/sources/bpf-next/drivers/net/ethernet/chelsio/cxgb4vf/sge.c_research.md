# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/sge.c

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/sge.c`
Implements the VF Scatter Gather Engine datapath: TX/RX queue mechanics, DMA mapping, NAPI receive polling, interrupt entry points, periodic maintenance, and queue allocation/free.

- Important queue-state symbols are `tx_sw_desc`, `rx_sw_desc`, `sge_txq`/`sge_fl` helpers like `txq_avail()`, `fl_cap()`, `reclaimable()`, and the low-bit RX DMA flags `RX_LARGE_BUF`/`RX_UNMAPPED_BUF`.
- TX path centers on `t4vf_eth_xmit()`: validates packet size, picks queue from `skb_get_queue_mapping()`, reclaims completed descriptors, maps DMA via `map_skb()`, builds firmware/CPL work requests, writes SGLs with `write_sgl()`, and rings the queue with `ring_tx_db()`.
- RX path centers on `process_responses()` and `t4vf_ethrx_handler()`: decodes response types, assembles `pkt_gl` from free-list buffers, does GRO via `do_gro()`, or builds an skb with `t4vf_pktgl_to_skb()`.
- Queue provisioning is split between `t4vf_sge_alloc_rxq()` and `t4vf_sge_alloc_eth_txq()`, which allocate coherent rings, issue `FW_IQ_CMD`/`FW_EQ_ETH_CMD`, compute BAR2 doorbell addresses, and prefill RX free lists.
- Interrupt integration is via NAPI (`napi_rx_handler()`), direct MSI-X handler (`t4vf_sge_intr_msix()`), shared MSI forwarding queue (`process_intrq()`), and top-level selector `t4vf_intr_handler()`.
- Chip-specific dependencies are pervasive: T4 vs T5/T6 doorbell formats, BAR2 support, FL doorbell encoding, LSO length fields, and congestion threshold decoding.
- Main risks are descriptor wraparound correctness, mixed ownership of RX pages, ordering barriers around doorbells, and the deliberate early `skb_orphan()`/delayed TX completion model that trades accounting purity for throughput.
- Study notes: track the queue invariants `pidx/cidx/in_use`, free-list `avail/pend_cred`, response-queue `gen/offset`, and the “leave one EQ unit empty” rule that prevents PIDX/CIDX aliasing.
