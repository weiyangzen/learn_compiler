# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx9.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx9.h`
- Purpose: GFX9 clear-state context defaults, laid out as eight data extents plus a section directory.
- Important symbols/config: `gfx9_SECT_CONTEXT_def_[1..8]` cover depth, scissor, clip, viewport, user clip planes, PS input layout, GS/tessellation state, streamout state, AA state, and color-buffer state. Notable defaults include `CB_TARGET_MASK`/`CB_SHADER_MASK = 0xffffffff`, `PA_CL_CLIP_CNTL = 0x00090000`, `PA_SU_SC_MODE_CNTL = 0x4`, `VGT_GS_PER_ES = 0x100`, `VGT_ES_PER_GS = 0x80`, `VGT_GS_PER_VS = 0x2`, `PA_SU_VTX_CNTL = 0x5`.
- Dependencies: uses `struct cs_extent_def` and `struct cs_section_def` with sentinels `{ 0, 0, 0 }` and `{ 0, SECT_NONE }`. No include guard is present.
- Integration role: provides the generation-tagged `gfx9_cs_data` table, so surrounding code can treat clear-state programming as data-driven by generation and section/offset/count triples.
- Risks: extent boundaries differ slightly from later generations, e.g. `def_1` count `212`, `def_2` starts at `0x0000a0d6`, `def_8` count `155`. Those details are ABI-sensitive; drift breaks register alignment. Missing include guard is another maintenance footgun.
- Study notes: GFX9 still has explicit DCC/CMASK/FMASK color programming per MRT and a broad legacy graphics-state image. It is a good baseline for comparing later GFX10/GFX11 additions.
