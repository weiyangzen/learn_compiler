# Research: sources/bpf-next/net/core/tso.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/tso.c`
- Purpose: helper library for building TSO/GSO segment headers, iterating segment payload data, and DMA-mapping payload regions for offload drivers.
- Important symbols: header/data walkers `tso_build_hdr`, `tso_build_data`, `tso_start`; DMA helpers `tso_dma_map_init`, `tso_dma_map_cleanup`, `tso_dma_map_count`, `tso_dma_map_next`; internal `tso_dma_iova_try`.
- Dependencies: skb layout helpers, TCP/UDP/IP header knowledge, VLAN protocol detection, DMA mapping API including IOVA fast path and per-region fallback.
- Integration role: offload-capable drivers can use this shared code to segment headers consistently and walk payload DMA ranges without duplicating skb-frag logic.
- Risks: DMA setup has two modes with different cleanup rules; callers must honor the iterator semantics and avoid per-region unmaps on the IOVA path. Header construction mutates IP ID / payload lengths / TCP sequence state in `struct tso_t`.
- Study notes: start with `tso_start()` to understand iterator initialization, then pair `tso_build_hdr` + `tso_build_data`, then layer in DMA mapping.
