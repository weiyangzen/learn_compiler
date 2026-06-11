# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/disp.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/disp.c`
- Purpose: central NV50+ display engine implementation: EVO channel allocation, DMA push-buffer management, encoder/connector/head creation, HDMI/audio/DP/MST behavior, atomic check/commit, runtime init/fini, and format modifier exposure.
- Important symbols/config: `nv50_dmac_create()` chooses VRAM pushbuffers on Pascal or via module param `kms_vram_pushbuf`; `nv50_disp_atomic_commit_tail()` sequences disable/flush/set/update across heads, planes, MST payloads, CRC contexts, and vblank events; `nv50_display_create()` allocates shared sync BO, core channel, outputs, CRTCs, cursor size limits, and format modifiers (`disp50xx_modifiers`, `disp90xx_modifiers`, `wndwc57e_modifiers`, `wndwca7e_modifiers`). Dependencies are broad: DRM atomic/MST/EDID/HDMI/audio helpers, NVIF/NVHW classes, nouveau connector/output helpers, PM runtime, and many local backends. Risk/study note: this file contains the highest integration complexity; key fragile areas are push-buffer wrapping, flush ordering, MST payload transitions, and the split between core-locked vs non-core window updates.
