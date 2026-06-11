# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm_internal.h

Source group: `group-001581-cfb63d7282f0`
Grouped report: `Docs/researches/groups/group-001581-cfb63d7282f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm_internal.h`
This is a very small internal-only header declaring `amdgpu_dpm_get_display_cfg(struct amdgpu_device *adev)`.

Purpose and integration:
- It separates one internal helper from the public PM header set.
- The name suggests it refreshes or retrieves display-related PM configuration for DPM logic, but only the prototype is visible here.

Risks and study notes:
- Minimal surface, but its existence signals a distinction between external PM APIs (`amdgpu_dpm.h`) and internal implementation helpers.
- No behavior is visible here, so useful follow-up is locating the implementation and call sites.
