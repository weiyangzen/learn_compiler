# Research: sources/bpf-next/include/net/xsk_buff_pool.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/xsk_buff_pool.h`

- Purpose: AF_XDP buffer-pool core definitions and low-level pool/DMA helpers shared by AF_XDP core and zero-copy drivers.
- Important symbols/configuration: `struct xdp_buff_xsk`, `xsk_dma_map`, `xsk_buff_pool`, private-space macros `XSK_PRIV_MAX`, helper macros `XSK_CHECK_PRIV_TYPE`, `XSK_TX_COMPL_FITS`, and many `xp_*` primitives for pool creation, device assignment, DMA map/unmap, buffer allocation, raw address translation, and metadata access.
- Dependencies: AF_XDP UAPI, DMA mapping, XDP core, page-backed UMEM, queue objects.
- Integration role: this is the backing storage and address/DMA translation layer behind `xdp_sock_drv.h` convenience wrappers.
- Risks/study notes: aligned vs unaligned chunk handling is central (`chunk_mask`, address extraction helpers); DMA page entries reuse low address bits as flags (`XSK_NEXT_PG_CONTIG_MASK`), so assumptions about page alignment are baked in; many helpers expose raw addresses and metadata pointers, so callers must preserve pool invariants.
