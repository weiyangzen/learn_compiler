# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran.h

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran.h`
Purpose: minimal public interface for Aldebaran reset support.

Important symbols:
- `aldebaran_reset_init(struct amdgpu_device *adev)`
- `aldebaran_reset_fini(struct amdgpu_device *adev)`

Dependencies/integration:
- Includes `amdgpu.h`; this header is consumed by ASIC init code that wires reset support into `amdgpu_device`.

Risks:
- Very thin API surface, so behavior is entirely defined by `aldebaran.c`; callers must understand that it allocates/frees `adev->reset_cntl`.

Study notes:
- This header exists only to expose reset lifecycle hooks; no register or IP definitions live here.
