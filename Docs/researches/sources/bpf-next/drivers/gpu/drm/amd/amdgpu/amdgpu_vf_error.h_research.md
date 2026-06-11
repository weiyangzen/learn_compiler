# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vf_error.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vf_error.h`
- Purpose: shared definitions for VF error encoding and error categories/subcodes.
- Important symbols: `AMDGIM_ERROR_CODE_FLAGS_TO_MAILBOX`, `AMDGIM_ERROR_CODE`, `enum AMDGIM_ERROR_VF`, and `enum AMDGIM_ERROR_CATEGORY`.
- Dependency surface: pure macro/enum header except for exported function declarations.
- Integration role: defines the VF-to-PF error taxonomy used by `amdgpu_vf_error.c` and expected to stay aligned with the AMD GIM driver.
- Risks: comment explicitly says enum values must stay identical to the GIM driver, so compatibility drift is a real protocol risk.
- Study notes: most useful as a protocol reference when reading callers of `amdgpu_vf_error_put`.
