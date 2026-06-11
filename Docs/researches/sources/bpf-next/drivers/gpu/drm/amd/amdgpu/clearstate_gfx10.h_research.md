# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx10.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx10.h`
- Purpose: static clear-state table for GFX10 context registers. The file is pure data: `gfx10_SECT_CONTEXT_def_[1..8]` hold default register values, `gfx10_SECT_CONTEXT_defs` maps each block to a register base offset and element count, and `gfx10_cs_data` exposes the section list.
- Important symbols/config: repeated non-zero defaults define the baseline raster/depth/blend state, e.g. scissor BR values `0x40004000`, scissor TL values with `0x80000000`, `CB_TARGET_MASK`/`CB_SHADER_MASK` as `0xffffffff`, viewport Z max as `0x3f800000`, `PA_CL_CLIP_CNTL = 0x00090000`, `PA_SU_SC_MODE_CNTL = 0x00000004`, `IA_MULTI_VGT_PARAM = 0x000000ff`.
- Dependencies: relies on externally defined `struct cs_extent_def`, `struct cs_section_def`, `SECT_CONTEXT`, and `SECT_NONE`. Register names are only present as comments; the ABI-relevant part is the array ordering plus the base offsets like `0x0000a000` and counts like `215`, `272`, `203`.
- Integration role: this is likely consumed by AMDGPU clear-state/command-stream setup for GFX10 so the driver can restore a known context image without spelling out each register write procedurally.
- Risks: heavily manual/generated data; any off-by-one in extent length, misplaced `HOLE`, or wrong register ordering silently corrupts programming. This header has no include guard, so accidental multiple inclusion in one translation unit would be unsafe.
- Study notes: compare with GFX9/VI/SI to see which state moved generations. GFX10 adds cache-control entries such as `DB_RMI_L2_CACHE_CONTROL` and keeps large color/depth/viewport tables split across multiple extents.
