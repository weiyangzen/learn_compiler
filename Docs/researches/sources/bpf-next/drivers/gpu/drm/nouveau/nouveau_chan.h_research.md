# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_chan.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_chan.h`
- Purpose: channel structure and exported channel APIs.
- Important symbols/config: `struct nouveau_channel` captures `nvif_chan`, CLI/VMM, userd memory/object, runlist/chid/inst/token, VRAM/GART/NVSW objects, push buffer state, fence pointer, DMA ring bookkeeping, sema BO/VMA, kill event, and killed flag.
- Dependencies/integration: shared by DMA, BO move, fence, and client setup code. Exported APIs are `nouveau_channel_new/del/idle/kill` and channel enumeration helpers.
- Risks/study notes: this is a mixed software/HW submission object; fields like `user_get`, `user_put`, `push.addr`, and `dma.*` are tightly coupled to ring management in `nouveau_dma.c`.
