# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`
- Purpose: GFXHUB/VM hub implementation for GC 11.5.0, handling page-table base programming, GART aperture setup, TLB/L2 enablement, VMID context configuration, invalidation programming, and protection-fault reporting.
- Important symbols/config: `gfxhub_client_ids[]`, `gfxhub_v11_5_0_vmhub_funcs`, and exported `gfxhub_v11_5_0_funcs`. Default cache register constants are `regGCVM_L2_CNTL3_DEFAULT`, `...4_DEFAULT`, `...5_DEFAULT`.
- Dependencies: `amdgpu`, `gfxhub_v11_5_0.h`, GC 11.5.0 register headers, `soc15_common.h`, and standard AMDGPU GMC/VM structures.
- Integration role: fills an `amdgpu_gfxhub_funcs` vtable used by higher-level VM/GART code; also initializes `adev->vmhub[AMDGPU_GFXHUB(0)]` register offsets and helper callbacks.
- Risks: SR-IOV paths intentionally skip some register programming and assume PF ownership; fault-enable logic can switch from default-page handling to crash-on-fault; `get_invalidate_req()` encodes a fixed legacy invalidation pattern, so register layout changes would be sensitive.
- Study notes: this file is structurally close to other gfxhub versions; the best anchor points are `gart_enable()`, `set_fault_enable_default()`, and `init()`.
