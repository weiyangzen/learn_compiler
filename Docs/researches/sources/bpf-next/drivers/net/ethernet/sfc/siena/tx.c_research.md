# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/tx.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/tx.c`
Implements the Siena runtime TX fast path. Important symbols are `__efx_siena_enqueue_skb()` for SKB submission, `efx_siena_hard_start_xmit()` for netdev TX entry, `efx_siena_xdp_tx_buffers()` for XDP TX, and the stop/wake batching logic in `efx_tx_maybe_stop_queue()` / `efx_tx_send_pending()`. Dependencies include `tx_common.c` for DMA mapping/unwind, PTP transmit helpers, queue/channel lookup helpers, and the Linux netdev/XDP APIs. Risks are mainly around queue-state correctness: TX failures free/drop the SKB but still return `NETDEV_TX_OK` intentionally, batching depends on `xmit_more` and shared channel state, and queue restart is suppressed during loopback selftest.
