# Research: sources/bpf-next/drivers/net/ethernet/sfc/tx_common.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tx_common.c`
- Purpose: common TX ring lifecycle, completion, DMA mapping, rollback, and software TSO fallback helpers shared by the main TX path.
- Important symbols: queue lifecycle (`efx_probe_tx_queue`, `efx_init_tx_queue`, `efx_fini_tx_queue`, `efx_remove_tx_queue`), completion helpers (`efx_dequeue_buffer`, `efx_xmit_done`, `efx_xmit_done_check_empty`), mapping helpers (`efx_tx_map_chunk`, `efx_tx_map_data`), and `efx_tx_tso_fallback()`.
- Dependencies: DMA APIs, driver NIC ops for TX ring setup/removal, PTP timestamp helpers, and `skb_gso_segment()` for software fallback.
- Integration role: this is the ring/accounting substrate under `tx.c` and `tx_tso.c`.
- Risks: DMA mapping of fragments can fail mid-packet; callers rely on `efx_enqueue_unwind()` plus careful ownership placement in the final descriptor. Completion path restarts stopped queues based on fill level after barriers.
- Study notes: the final descriptor of each mapped fragment carries the unmap responsibility, and only the final fragment of the packet carries the `skb` ownership for completion.
