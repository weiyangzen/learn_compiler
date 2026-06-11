# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_xsk.c

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_xsk.c`
- Purpose: AF_XDP zero-copy support for the PF driver, covering pool enable/disable, XDP execution on zero-copy RX buffers, zero-copy RX/TX ring servicing, cleanup, and wakeup handling.
- Important symbols/configuration: `ixgbe_xsk_pool` gates queue/pool usage on both an attached XDP program and `af_xdp_zc_qps`; `ixgbe_xsk_pool_enable`/`disable` DMA-map or unmap the `xsk_buff_pool` and reconfigure queue state; `ixgbe_run_xdp_zc` executes the loaded XDP program and handles `PASS/TX/REDIRECT/DROP/ABORTED`; `ixgbe_alloc_rx_buffers_zc` posts XSK buffers into RX descriptors; `ixgbe_clean_rx_irq_zc` is the main zero-copy RX poll loop; `ixgbe_xmit_zc` and `ixgbe_clean_xdp_tx_irq` manage XSK TX descriptors and completion; `ixgbe_xsk_wakeup` rearms NAPI/interrupt processing.
- Dependencies: uses AF_XDP/XDP kernel APIs from `<net/xdp_sock_drv.h>` and `<net/xdp.h>`, plus ixgbe core ring helpers such as `ixgbe_txrx_ring_disable`, `ixgbe_determine_xdp_ring`, `ixgbe_xmit_xdp_ring`, and stats/update helpers from `ixgbe_txrx_common.h`.
- Integration role: plugs into queue lifecycle and NAPI paths so selected queues can switch from normal page-backed RX/TX handling to XSK buffer ownership with zero-copy semantics.
- Risks: descriptor/accounting logic is subtle around `next_to_use`/`next_to_clean`, discard handling for multi-buffer/non-EOP packets, and need-wakeup state transitions; `XDP_TX` uses optional locking via `ixgbe_xdp_locking_key`; failures in redirect or buffer allocation can leave queues in wakeup-required mode and reduce forward progress if not handled precisely.
- Study notes: focus on the ownership transitions of `bi->xdp` and on how `IXGBE_XDP_*` result codes feed the RX loop. The code is easier to understand if you trace one packet through `alloc_rx_buffers_zc -> clean_rx_irq_zc -> run_xdp_zc -> pass/tx/redirect cleanup`.
