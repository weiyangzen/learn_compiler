# Research: sources/bpf-next/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.h

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.h`
Purpose: declares the small exported API for the XCP DRM-device helper.

Important symbols/configuration:
- `amdgpu_xcp_drm_dev_alloc`
- `amdgpu_xcp_drm_dev_free`
- `amdgpu_xcp_drv_release`

Dependencies:
- Requires `struct drm_device` from included consumers.

Integration role:
- Lets other AMDGPU code allocate/free XCP-specific DRM devices without exposing internal pool state.

Risks:
- Header is intentionally thin; callers need to know allocation semantics from the `.c` file.

Study notes:
- Use together with the Makefile and implementation to understand the entire submodule surface; there is no additional abstraction here.
