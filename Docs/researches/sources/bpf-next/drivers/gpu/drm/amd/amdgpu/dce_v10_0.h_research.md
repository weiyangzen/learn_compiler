# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v10_0.h

Source group: `group-001336-f9163b0fcd40`
Grouped report: `Docs/researches/groups/group-001336-f9163b0fcd40_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v10_0.h`

Purpose: Minimal public header for the DCE 10.x display backend.

Important symbols/configuration:
- Exports `dce_v10_0_ip_block` and `dce_v10_1_ip_block`.
- Declares `dce_v10_0_disable_dce(struct amdgpu_device *adev)` for pre-driver or reset-time shutdown of the display engine.

Dependencies/integration:
- Assumes `struct amdgpu_device` and `struct amdgpu_ip_block_version` are defined by broader AMDGPU headers.
- Acts as the small interface boundary between generic AMDGPU code and the DCE 10 implementation file.

Risks/study notes:
- No private structs or register definitions live here; all meaningful behavior is in the `.c`.
- The header exposes two IP block versions sharing one function table, so version differentiation is done by registration metadata, not separate code paths here.
