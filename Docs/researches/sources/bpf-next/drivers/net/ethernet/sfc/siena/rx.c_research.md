# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/rx.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/rx.c`
- Purpose: RX completion second stage: validate packet lengths, sync/recycle DMA-backed buffers, run XDP, construct SKBs or GRO frags, attach timestamps, and deliver packets upward.
- Important symbols/configuration: `efx_siena_rx_packet()`, `__efx_siena_rx_packet()`, `efx_rx_mk_skb()`, `efx_rx_deliver()`, `efx_do_xdp()`, `EFX_SKB_HEADERS`, `EFX_MAX_RX_PREFIX_SIZE`.
- Dependencies: `rx_common.*` for recycling/freeing/GRO helpers, XDP APIs, PTP attach helper from `ptp.h`, loopback self-test hooks, and networking stack SKB APIs.
- Integration role: bridges hardware RX descriptor completion into Linux packet delivery, with optional XDP fast path and PTP timestamp propagation.
- Risks: XDP is rejected for multi-fragment packets and those drops are counted as “bad”; `XDP_PASS` may shift the data pointer and must restore the saved RX prefix; overlength packets are marked discard and counted; header copy path allocates an SKB and can drop on memory pressure.
- Study notes: `efx_siena_rx_packet()` is the bookkeeping/DMA phase, while `__efx_siena_rx_packet()` is the payload-touching phase.
