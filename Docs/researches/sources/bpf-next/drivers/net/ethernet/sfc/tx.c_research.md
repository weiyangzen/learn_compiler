# Research: sources/bpf-next/drivers/net/ethernet/sfc/tx.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tx.c`
- Purpose: main transmit datapath for `sfc`, covering copybreak, optional PIO fast path, DMA mapping, GSO/TSO dispatch, XDP TX, queue flow control, and TX completion of single-buffer events.
- Important symbols: `__efx_enqueue_skb()` is the core SKB enqueue path; `efx_tx_maybe_stop_queue()` handles stop/wake thresholds; `efx_xdp_tx_buffers()` is the XDP TX entry; `efx_hard_start_xmit()` is the netdev xmit hook.
- Dependencies: shared queue/ring helpers from `tx_common`, NIC ops (`efx_nic_push_buffers`, `efx_nic_tx_is_empty`), TSO helpers (`efx_enqueue_skb_tso`, `efx_ef10_tx_tso_desc`), and optional PTP timestamp transmit path.
- Integration role: selects among TSO, PIO, copy, and generic DMA-mapped transmission, updates queue accounting, and coordinates per-channel `xmit_more` doorbell behavior across all TX queues in a channel.
- Risks: queue stop/start logic is race-sensitive and uses barriers around stale/fresh read counters. PIO is only safe when all sibling TX queues are empty. Error paths must unwind partially built descriptors correctly.
- Study notes: the `EFX_USE_PIO` sections are compile-time optional. XDP TX can either use dedicated queues or borrow netstack queues, which changes locking and stop/wake behavior.
