# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_chan.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_chan.c`
- Purpose: channel lifecycle management: allocate push buffers, create channel/userd/ctxdma objects, initialize DMA submission state, attach fence contexts, and handle channel kill/idle flows.
- Important symbols/config: module param `nouveau_vram_pushbuf`; core functions `nouveau_channel_new`, `nouveau_channel_del`, `nouveau_channel_idle`, `nouveau_channels_init`, plus internal `nouveau_channel_prep/ctor/init`, `nouveau_channel_wait/kick`, and kill event handler. Host class selection spans NV03 through Blackwell GPFIFO classes.
- Dependencies/integration: central glue between CLI/device/VMM objects, BO allocation (`nouveau_bo_new_map[_gpu]`), DMA submission (`nouveau_dma.h`), fence management, SVMM join/part, and NVIF channel constructors (`nvif_chan506f/906f/c36f_ctor`).
- Risks/study notes: many family-dependent object-creation rules: push buffer backing, ctxdma necessity, sema BO only on Fermi+, USERD in separate VRAM memory on Volta+, and different runlist/channel accounting. Study in order: `nouveau_channel_prep()`, then `ctor()`, then `init()`.
