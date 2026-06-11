# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dma.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dma.c`
- Purpose: low-level DMA ring space management for legacy push-buffer submission.
- Important symbols/config: `READ_GET()` reads/validates the hardware GET pointer and detects timeouts; `nouveau_dma_wait()` waits for ring space, handles wraparound, emits jump-back commands, and avoids GET/PUT races around the skip area.
- Dependencies/integration: tightly coupled to `struct nouveau_channel` fields and macros from `nouveau_dma.h`; used by `RING_SPACE()` in push submission paths.
- Risks/study notes: the skip-area logic is the key subtlety: it exists to avoid a hardware race when jumping to the current PUT offset. Misunderstanding this logic would easily introduce lockups or false idle detection.
