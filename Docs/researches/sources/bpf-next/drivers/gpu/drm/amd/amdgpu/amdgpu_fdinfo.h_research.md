# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.h`
- Purpose: declarations for fdinfo/statistics helpers.
- Important symbols/config: declares `amdgpu_get_ip_count()` and `amdgpu_show_fdinfo()`.
- Dependencies: pulls in scheduler, DRM file, ring, sync, and ID headers because callers likely need AMDGPU internal types.
- Integration role: included where fdinfo generation or IP-count helpers are needed.
- Risks/study notes: include guard name `__AMDGPU_SMI_H__` does not match filename, which is harmless if unique but easy to confuse during maintenance.
