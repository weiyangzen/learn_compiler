# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx11.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx11.h`
- Purpose: GFX11 successor to the clear-state tables, again exporting `gfx11_SECT_CONTEXT_def_[1..7]`, the extent directory `gfx11_SECT_CONTEXT_defs`, and top-level `gfx11_cs_data`.
- Important symbols/config: visible deltas versus GFX10 include renamed/reserved DB registers, `CP_PIPEID` instead of `CP_RINGID`, new FSR/VRS controls (`PA_SC_FSR_*`, `PA_SC_VRS_*`, `PA_CL_VRS_CNTL`), `CB_FDCC_CONTROL`/`CB_COLORn_FDCC_CONTROL`, `SPI_BARYC_SSAA_CNTL`, scratch base registers, stereo state, and `SX_PS_DOWNCONVERT_CONTROL`. Extent 7 is much larger (`282` entries at `0x0000a2a6`) and folds in state that was split across later extents in older generations.
- Dependencies: same clear-state metadata types and section constants as other headers; guarded by `#ifndef __CLEARSTATE_GFX11_H_`.
- Integration role: generation-specific context-image definition for GFX11. The top-level `gfx11_cs_data` gives a single `SECT_CONTEXT` section terminated by `{ 0, SECT_NONE }`.
- Risks: large sparse regions full of `HOLE` entries make maintenance brittle. Register renames (`CB_DCC_CONTROL` to `CB_FDCC_CONTROL`, `GE_MAX_OUTPUT_PER_SUBGROUP`, new VRS/FSR state) mean copying older tables forward incorrectly would be easy.
- Study notes: the structure is still “array of defaults + extent map”, but GFX11 clearly expands variable-rate shading and framebuffer-compression state. It is useful to diff extent base/count changes against GFX10 when tracing command-stream compatibility.
