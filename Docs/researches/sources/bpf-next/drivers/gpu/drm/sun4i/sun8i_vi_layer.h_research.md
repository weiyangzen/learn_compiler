# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_layer.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_layer.h`
Purpose: VI-layer register definitions and plane constructor prototype.

- Important symbols: per-layer attr/size/coord/pitch/address macros, overlay size and coarse downscaling registers, FCC global alpha register, RGB mode and alpha field definitions, downscale packing helpers `DS_N`/`DS_M`.
- Dependencies: DRM plane types, generic `GENMASK/BIT` macros from kernel includes.
- Integration role: hardware contract for `sun8i_vi_layer.c`.
- Risks/study notes: DE3-only alpha bits and DE2 FCC alpha handling coexist in the same header, so SoC generation checks in the C file are essential to avoid programming invalid fields.
