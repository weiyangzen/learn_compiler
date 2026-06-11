# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head917d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head917d.c`
- Purpose: `917d` refinement over `907d`, mainly extending cursor size support and base-channel usage flags.
- Key details: `head917d_curs_layout()` accepts 32/64/128/256 cursor sizes based on framebuffer width; `head917d_base()` adds `BASE_LUT = USAGE_1025`; `head917d_dither()` uses `NV917D` registers. Integration role: generation-specific delta layer while reusing most `907d` methods. Study note: visible differences track Maxwell/Pascal cursor/LUT capabilities.
