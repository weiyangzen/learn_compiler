# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ring.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ring.c`
- Purpose: generic TX/RX ring memory management and data-path logic, including page recycling, DMA mapping/unmapping, RX clean/fill, TX clean, and XDP receive/transmit integration.
- Important symbols/config: RX page lifecycle helpers `aq_alloc_rxpages`/`aq_get_rxpages`; ring allocation/init/free; queue state management `aq_ring_update_queue_state`; TX reclaim `aq_ring_tx_clean`; XDP path `aq_xdp_xmit`, `aq_xdp_run_prog`, `__aq_ring_xdp_clean`; skb RX path `__aq_ring_rx_clean`; HW timestamp RX cleanup for PTP.
- Dependencies/integration: uses `aq_nic` queue mappings, `aq_ptp_extract_ts`, `aq_vec` NAPI context, XDP core helpers, and hardware-specific descriptor interpretation supplied earlier by `hw_*_rx_receive`.
- Risks/study notes: RX page reuse logic depends on page refcounts and per-ring `page_offset/frame_max/tail_size`; XDP multibuffer handling is present and conditioned on `prog->aux->xdp_has_frags`; cleaning logic for jumbo/LRO chains is fragile and worth tracing with descriptor producer logic; PTP RX trims timestamp trailers before skb delivery.
