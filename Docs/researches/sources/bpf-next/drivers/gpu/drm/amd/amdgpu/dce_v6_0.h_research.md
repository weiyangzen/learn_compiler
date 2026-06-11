# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v6_0.h

Source group: `group-001336-f9163b0fcd40`
Grouped report: `Docs/researches/groups/group-001336-f9163b0fcd40_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v6_0.h`

Purpose: Minimal public header for the DCE 6.x backend.

Important symbols/configuration:
- Exports `dce_v6_0_ip_block` and `dce_v6_4_ip_block`.
- Declares `dce_v6_0_disable_dce(struct amdgpu_device *adev)`.

Dependencies/integration:
- Serves as the external declaration point for generic AMDGPU code that selects or shuts down the DCE 6 implementation.

Risks/study notes:
- Like the DCE 10 header, this is intentionally thin; all operational detail is in the `.c`.
- `v6_0` and `v6_4` share the same implementation entrypoints from this interface.
