# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_tx.c

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_tx.c`
Purpose: TX datapath for `funeth`, including DMA mapping, descriptor formatting, TSO/USO/checksum offload metadata, kTLS tagging, queue flow control, completion reclaim, and XDP TX.

Important symbols/configuration:
- XDP cleanup thresholds:
  - `FUN_XDP_CLEAN_THRES`
  - `FUN_XDP_CLEAN_BATCH`
- DMA/descriptor helpers:
  - `fun_map_pkt()`
  - `txq_end()`, `txq_to_end()`
  - `tx_req_ndesc()`
  - `fun_write_gl()`
- TLS:
  - `fun_tls_tx()` decides HW offload vs software encrypt fallback.
- Packet descriptor emission:
  - `write_pkt_desc()`
- Queue accounting/flow control:
  - `fun_txq_avail()`
  - `fun_tx_check_stop()`
  - `fun_txq_may_restart()`
- Netdev TX entry:
  - `fun_start_xmit()`
- Completion cleanup:
  - `txq_hw_head()`
  - `fun_unmap_pkt()`
  - `fun_txq_reclaim()`
  - `fun_txq_napi_poll()`
- XDP TX:
  - `fun_xdpq_clean()`
  - `fun_xdp_tx()`
  - `fun_xdp_xmit_frames()`
- Queue purge and lifecycle:
  - `fun_txq_purge()`, `fun_xdpq_purge()`
  - `fun_txq_create_sw()`, `fun_txq_create_dev()`
  - `funeth_txq_create()`, `funeth_txq_free()`

Dependencies:
- Linux DMA, skbuff, TCP/IP header helpers, XDP, TLS.
- Internal queue/resource/admin helpers from `funeth.h`, `funeth_txrx.h`, `funeth_ktls.h`, `fun_queue.h`, and tracepoints.

Integration role:
- Formats the device’s TX request descriptors and gather lists from skbs or XDP frames.
- Handles both normal netdev TX queues and XDP-only TX queues with shared queue object type.
- Binds each device SQ to an ETH flow via control-plane helpers in `funeth_main.c`.

Risks:
- Descriptor layout spans ring end with wraparound gather-list writing; correctness depends on `fun_write_gl()` and reclaim mirroring in `fun_unmap_pkt()`.
- Software TLS fallback changes the skb object; callers correctly continue with returned skb, but this pattern is easy to break.
- Queue stop/wake logic depends on memory barriers pairing TX and NAPI reclaim.
- XDP and skb paths share mapping/unmapping helpers but store different completion payloads in the union `funeth_tx_info`.
- `fun_txq_create_sw()` returns `NULL` on failure, unlike RX path which returns `ERR_PTR`; callers handle that here but the asymmetry is notable.

Study notes:
- For offloads, start at `write_pkt_desc()`: it encodes the driver’s model of inner/outer headers, checksum work, segmentation, and optional TLS trailer metadata.
- Compare skb TX and XDP TX paths to see how much of the hardware format is reused.
