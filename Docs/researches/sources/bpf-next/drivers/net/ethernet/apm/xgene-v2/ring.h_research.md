# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ring.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ring.h`
- Purpose: defines v2 descriptor format, DMA register map, descriptor bit layout, and ring software state.
- Important symbols/config: `struct xge_raw_desc`, `struct pkt_info`, `struct xge_desc_ring`, ring size/count constants, and `SET_BITS`/`GET_BITS` helpers for 64-bit descriptors.
- Dependencies/integration: used by `main.c` and `ring.c` for TX/RX ownership, packet length, and next-pointer encoding.
- Risks/study notes: descriptor field layout is ABI-critical; `SLOT_EMPTY`/`E` encoding drives queue availability semantics and is central to TX/RX correctness.
