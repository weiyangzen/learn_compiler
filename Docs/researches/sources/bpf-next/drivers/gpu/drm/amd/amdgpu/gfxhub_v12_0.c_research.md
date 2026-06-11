# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c`
- Purpose: single-instance GFXHUB implementation for GC 12.0, broadly analogous to v11.5.0 but using GC 12.0 register definitions and fault-status field names.
- Important symbols/config: `gfxhub_client_ids[]`, default `regGCVM_L2_CNTL{3,4,5}_DEFAULT`, `gfxhub_v12_0_vmhub_funcs`, and exported `gfxhub_v12_0_funcs`.
- Dependencies: `amdgpu`, `gfxhub_v12_0.h`, GC 12.0 register headers, `soc24_enum.h`, `soc15_common.h`.
- Integration role: provides VM hub setup, GART enable/disable, invalidate request encoding, fault printing, and `adev->vmhub[AMDGPU_GFXHUB(0)]` offset initialization for GC 12.0 devices.
- Risks: same SR-IOV split as v11.5.0; `setup_vmid_config()` has slightly mixed offset usage (`RREG32_SOC15_OFFSET(..., i)` then writes using `i * hub->ctx_distance`), so this area is worth double-checking in future edits; fault-stop behavior again controls crash vs default-page semantics.
- Study notes: compare side-by-side with v11.5.0 to isolate architectural deltas; most logic is parallel except for register naming and minor addressing details.
