# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bgmac.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac.h`
- Shared BGMAC hardware/driver header: register map, DMA descriptor bits, feature flags, ring sizes, RX buffer geometry, driver structs, and transport abstraction callbacks.
- Important symbols are `struct bgmac`, `struct bgmac_dma_ring`, `struct bgmac_dma_desc`, `struct bgmac_slot_info`, the `BGMAC_FEAT_*` matrix, and inline accessors (`bgmac_read/write`, `bgmac_umac_*`, `bgmac_idm_*`, `bgmac_phy_connect`).
- Depends on `unimac.h` and generic netdevice types. It integrates the BCMA/platform frontends with the common core by standardizing the callback surface and shared state layout.
- Risks/study notes: RX/TX slot arrays are dimensioned using `BGMAC_RX_RING_SLOTS`, so TX rings carry oversized slot storage; `BGMAC_FEAT_IDM_MASK` is a behavior flag despite the name reading like a mask; buffer offset constants (`BGMAC_RX_BUF_OFFSET`, `BGMAC_RX_FRAME_OFFSET`) encode non-obvious DMA/header alignment assumptions.
