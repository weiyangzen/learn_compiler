# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.h

Source group: `group-001344-106786513131`
Grouped report: `Docs/researches/groups/group-001344-106786513131_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.h`
- Purpose: tiny public header for the generic GFX9 block interface used by later ASIC-specific code.
- Important symbols:
  - `gfx_v9_0_ip_block`: exported `amdgpu_ip_block_version` descriptor for the GFX9 IP block.
  - `gfx_v9_0_select_se_sh(...)`: helper to select shader engine / shader array / instance, with `xcc_id` support.
- Dependencies: relies on `struct amdgpu_device`, `u32`, and `struct amdgpu_ip_block_version` from surrounding amdgpu headers.
- Integration role: gives other files a stable entry point for GFX9 registration and register-window selection; `gfx_v9_4_2.c` visibly uses the selector in power-brake setup.
- Risks: only declarations are visible, so correctness depends on out-of-line implementation; callers clearly rely on `0xffffffff` as broadcast sentinel and must pass the right `xcc_id`.
- Study note: treat this as a shared contract header, not behavior; real semantics are visible only at call sites.
