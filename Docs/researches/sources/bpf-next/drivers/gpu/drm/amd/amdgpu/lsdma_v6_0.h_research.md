# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/lsdma_v6_0.h

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/lsdma_v6_0.h`
- Purpose: declaration header for LSDMA `6.0`.
- Important symbols: `extern const struct amdgpu_lsdma_funcs lsdma_v6_0_funcs;`
- Dependencies: includes `soc15_common.h` for register access environment.
- Integration role: exposes the versioned function table to generic LSDMA code.
- Risks/study notes: no local policy, just version binding.
