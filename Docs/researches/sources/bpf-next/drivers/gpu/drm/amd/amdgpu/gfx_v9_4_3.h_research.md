# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.h

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.h`
- Purpose: tiny public header for the GC 9.4.3 IP block.
- Important symbols/config: exports `gfx_v9_4_3_ip_block` and `gfx_v9_4_3_xcp_funcs`.
- Dependencies: depends on surrounding AMDGPU type declarations; no local logic.
- Integration role: lets other AMDGPU compilation units register the IP block and XCP callbacks without including the large `.c` body.
- Risks: minimal; changes here are ABI-facing because symbol names are consumed elsewhere.
- Study notes: this header confirms the `.c` file exposes both normal IP lifecycle hooks and separate XCP partition hooks.
