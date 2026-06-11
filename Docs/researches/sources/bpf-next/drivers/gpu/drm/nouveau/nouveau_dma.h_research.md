# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dma.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dma.h`
- Purpose: DMA push-buffer helpers, constants, and ring macros.
- Important symbols/config: `NOUVEAU_DMA_SKIPS`, `NV50_DMA_PUSH_MAX_LENGTH`, `NV50_DMA_IB_MAX`, DMA object handles (`NvDmaFB`, `NvDmaTT`, etc.), and the core macros/helpers `RING_SPACE()`, `OUT_RING()`, `WRITE_PUT`, `FIRE_RING()`, `WIND_RING()`.
- Dependencies/integration: used by channel init, legacy DMA submission, and BO move helpers. `WRITE_PUT` writes through the channel’s user object and depends on push-buffer BO mapping.
- Risks/study notes: these macros directly encode submission ordering requirements (`mb()`, readback before PUT write). They are performance-critical and hardware-semantics-sensitive, not generic queue helpers.
