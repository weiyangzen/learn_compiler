# Research: sources/bpf-next/drivers/net/ethernet/sfc/tx_tso.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tx_tso.c`
- Purpose: legacy “TSOv1” segmentation path, emitting option descriptors plus mapped header/payload fragments when firmware supports the older TSO mechanism.
- Important symbols: `struct tso_state` tracks segmentation progress; `tso_start()`, `tso_get_fragment()`, `tso_start_new_packet()`, `tso_fill_packet_with_fragment()`, and public `efx_enqueue_skb_tso()`.
- Dependencies: TX queue helpers from `tx.h`, driver-specific descriptor macros, DMA APIs, and TCP/IP header parsing from SKB helpers.
- Integration role: used by `__efx_enqueue_skb()` when `tx_queue->tso_version == 1`; otherwise other paths handle TSO or software fallback.
- Risks: relies on many packet shape assumptions validated mostly with `EFX_WARN_ON_*` rather than hard rejects. Partial DMA mapping cleanup on failure is delicate. Only TCP over IPv4/IPv6 is supported.
- Study notes: each new segment begins with an option descriptor carrying TCP flags, IP ID, and sequence number, followed by a header descriptor; the final segment takes ownership of the header DMA unmap.
