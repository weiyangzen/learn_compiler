# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/lut.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/lut.c`
Manages LUT VRAM buffers and loads DRM color LUT blobs into mapped memory. `nv50_lut_load()` either uploads the blob or synthesizes a 1024-entry identity table; `nv50_lut_init()` allocates two VRAM buffers sized by display class (`257` vs `1025` entries), and `nv50_lut_fini()` tears them down. Dependencies are DRM color-management helpers and `nvif_mem_ctor_map`; study note: double-buffering is explicit via `mem[2]`, and risks are fixed-size assumptions and class-based sizing that must stay aligned with per-window/head LUT programming.
