# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/fbmem.h

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/fbmem.h`
Framebuffer aperture helpers and old PFB register definitions used by memory-initialization code. `fbmem_init/peek/poke/readback()` provide direct BAR1-backed probing primitives, making this effectively ABI-critical utility code for legacy devinit memory sizing logic. Risk is obvious: raw probing against VRAM requires exact ordering and assumes the mapping resource is valid.
