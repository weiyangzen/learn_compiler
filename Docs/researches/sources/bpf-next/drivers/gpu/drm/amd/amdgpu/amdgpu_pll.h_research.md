# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.h

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.h`
- Purpose: narrow interface for PLL calculation and PLL-sharing queries.
- Important symbols: prototypes for `amdgpu_pll_compute()`, `amdgpu_pll_get_use_mask()`, `amdgpu_pll_get_shared_dp_ppll()`, `amdgpu_pll_get_shared_nondp_ppll()`.
- Dependencies: relies on `struct amdgpu_device`, `struct amdgpu_pll`, and DRM CRTC types from included headers elsewhere.
- Integration role: separates display code from the implementation details in `amdgpu_pll.c`.
- Risks/study notes: header is minimal; the real constraints live in `struct amdgpu_pll` flags and the display pipeline code that supplies those structures.
