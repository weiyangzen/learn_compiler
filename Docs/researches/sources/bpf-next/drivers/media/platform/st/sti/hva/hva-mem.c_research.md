# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-mem.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-mem.c`
- Purpose: DMA buffer allocator/free helper for HVA encoder resources.
- Important symbols: `hva_mem_alloc()` and `hva_mem_free()`, backed by `struct hva_buffer`.
- Dependencies: `hva.h`, `hva-mem.h`, DMA API, devm allocation.
- Integration role: used by `hva-h264.c` to allocate sequence info, reference/reconstructed frames, and task descriptors.
- Risks: buffer wrappers are devm-allocated but DMA memory itself is manually freed, so call pairing matters; no NULL checks in free.
- Study notes: unlike DELTA’s helper, this one allocates a separate metadata object per buffer and returns it via double pointer.
