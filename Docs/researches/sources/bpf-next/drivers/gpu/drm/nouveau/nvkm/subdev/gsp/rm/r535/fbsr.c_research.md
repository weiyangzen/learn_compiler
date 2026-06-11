# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fbsr.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fbsr.c`
- Purpose: framebuffer suspend/resume save-restore support using RM-managed DMA-backed copies.
- Important symbols: local `struct fbsr`/`fbsr_item`, `r535_fbsr_memlist()`, `fbsr_init()`, `fbsr_send()`, `r535_fbsr_suspend()/resume()`, and `r535_instmem_new()` wrapper.
- Dependencies/integration: depends on instmem object lists, GSP scatter-gather helpers, RM internal FBSR controls, and VRAM/sysmem memory-list RPCs.
- Risks/study notes: bookkeeping is multi-stage and failure-sensitive; runtime-suspend flag is present but unused in visible logic; preserved regions are selected by policy embedded here.
