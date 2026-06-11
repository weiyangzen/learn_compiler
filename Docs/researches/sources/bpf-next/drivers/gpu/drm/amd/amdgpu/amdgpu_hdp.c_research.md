# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.c`
- Purpose: HDP shared helpers for RAS registration and cache flush/invalidate dispatch.
- Important symbols/configuration: `amdgpu_hdp_ras_sw_init`, `amdgpu_hdp_generic_flush`, `amdgpu_hdp_invalidate`, and `amdgpu_hdp_flush`.
- Dependencies: RAS block registration, KFD MMIO remap registers, NBIO `get_memsize`, and either `asic_funcs` or `hdp.funcs` callback tables.
- Integration role: bridges common code to ASIC-specific HDP cache maintenance, with a generic MMIO fallback for flush.
- Risks: the generic flush fallback writes directly through a remapped MMIO register and depends on side effects from `get_memsize`; invalidate/flush silently prefer `asic_funcs` over `hdp.funcs`, so callback layering matters.
- Study notes: this file is intentionally thin; the real behavior depends on which callback table is populated on the device.
