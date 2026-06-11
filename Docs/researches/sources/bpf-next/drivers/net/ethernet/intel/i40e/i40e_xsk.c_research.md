# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_xsk.c

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_xsk.c`
- Purpose: AF_XDP zero-copy support for `i40e`, including XSK pool attach/detach, zero-copy Rx buffer management, XDP execution, AF_XDP Tx emission, and queue wakeup/cleanup.
- Important symbols: `i40e_xsk_pool_setup()`, `i40e_clean_rx_irq_zc()`, `i40e_alloc_rx_buffers_zc()`, `i40e_run_xdp_zc()`, `i40e_clean_xdp_tx_irq()`, and `i40e_xsk_wakeup()`; `i40e_realloc_rx_xdp_bi()` swaps Rx software-ring layout between normal and XSK mode.
- Dependencies/config: depends on `xdp_sock_drv.h`, `bpf_trace.h`, `i40e_txrx_common.h`, XSK DMA mapping helpers, XDP redirect helpers, and driver queue-pair enable/disable hooks; `PKTS_PER_BATCH` batching is defined in the companion header.
- Integration role: plugs AF_XDP into normal `i40e` NAPI/Rx/Tx rings while reusing XDP rings for `XDP_TX`; it sits at the fast path boundary between NIC descriptors and XSK pool buffers.
- Risks: ring index wrap, partial multi-buffer packet assembly, and pool mode transitions while interface is running are the sensitive areas; zero-copy mode also has dual ownership rules (`xsk_buff_free`, `xdp_return_frame`, DMA sync) that are easy to break.
- Study notes: first follow pool enable/disable, then Rx path (`alloc buffers` -> `clean_rx_irq_zc` -> `run_xdp_zc` -> `handle_xdp_result_zc`), then Tx completion path; note the special `need_wakeup` behavior affecting return values and wakeup flags.
