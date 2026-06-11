# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_rx.c

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_rx.c`
- Purpose: GQI RX datapath, including descriptor consumption, page/QPL refill, skb/XDP handling, fragment assembly, and ring alloc/free/start/stop.
- Important symbols: allocation/lifecycle (`gve_rx_alloc_ring_gqi`, `gve_rx_prefill_pages`, `gve_rx_write_doorbell`), packet path (`gve_rx`, `gve_clean_rx_done`, `gve_rx_poll`), buffer recycling helpers (`gve_rx_can_recycle_buffer`, `gve_rx_flip_buff`, `gve_rx_refill_buffers`), and XDP redirect/tx helpers.
- Dependencies: descriptor ABI from `gve_desc.h`, queue/resource helpers from `gve_main.c`, and generic XDP/XSK interfaces.
- Integration role: implements the non-DQO RX backend selected by `gve_main.c`; maintains per-packet context for multi-fragment packets and updates software counters consumed by stats code.
- Risks: pagecnt-bias logic must stay consistent with copy/flip/recycle decisions; incomplete multi-fragment packets or unexpected sequence numbers trigger reset; QPL mode may copy to a secondary pool when direct reuse is unsafe, trading memory pressure for correctness.
- Study notes: XDP only runs on single-fragment packets here; small packets may take `rx_copybreak` copy path; QPL raw-addressing behavior differs sharply in refill semantics.
