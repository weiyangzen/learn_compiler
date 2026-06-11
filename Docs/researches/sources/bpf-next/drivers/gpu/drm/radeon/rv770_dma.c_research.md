# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv770_dma.c

Source group: `group-001794-10a6b2aac869`
Grouped report: `Docs/researches/groups/group-001794-10a6b2aac869_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_dma.c`
- Purpose: DMA-engine copy implementation for RV770-family GPUs, used for GPU page moves.
- Important symbols: `rv770_copy_dma()` builds one or more `DMA_PACKET_COPY` commands, synchronizes against a reservation object, emits a fence, and returns that fence to the caller.
- Dependencies: Radeon ring APIs, sync/fence helpers, `dma_resv`, and DMA packet macros from `rv770d.h`.
- Integration role: fits the Radeon TTM/copy callback path for BO migration and paging work on r7xx hardware.
- Risks: transfers are chunked by a `0xFFFF` dword hardware limit; callers must already provide sane GPU addresses/page counts. Address writes mask low two bits, so alignment assumptions are implicit rather than validated.
- Study notes: the ring reservation size formula (`num_loops * 5 + 8`) reflects 5 dwords per copy packet plus fence/overhead.
