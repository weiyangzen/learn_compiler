# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx12.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_gfx12.h`
- Purpose: much smaller GFX12 clear-state definition focused on a handful of context ranges rather than the broad pipeline coverage seen in older files.
- Important symbols/config: six arrays `gfx12_SECT_CONTEXT_def_[1..6]` cover `mmPA_SC_VPORT_*`, `mmPA_CL_PROG_NEAR_CLIP_Z`, `mmPA_RATE_CNTL`, `mmCP_PERFMON_CNTX_CNTL`, cliprect extension regs, HIZ/HIS state, binner timeout/batch limit, and `mmCB_MEM[0..7]_INFO`. Extents start at offsets `0x0000a03e`, `0x0000a0cc`, `0x0000a0d8`, `0x0000a0db`, `0x0000a2e5`, and `0x0000a3c0`.
- Dependencies: same `cs_extent_def`/`cs_section_def` framework; guarded by `__CLEARSTATE_GFX12_H_`.
- Integration role: exposes `gfx12_cs_data` for `SECT_CONTEXT`, but the visible coverage is intentionally narrow compared with GFX9-GFX11. The `mm`-prefixed comments track register naming directly rather than older bare symbolic comments.
- Risks: because this file only lists selected ranges, a caller must pair it with the correct generation-specific programming path; mixing assumptions from older larger tables would be wrong. The compact layout also makes each extent boundary more critical.
- Study notes: the visible GFX12 model looks more modular and less monolithic. The shift toward viewport, clip-rect extension, hierarchical Z/state-cache, and CB memory info is the main generational clue here.
