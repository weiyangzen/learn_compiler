# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.h`
Defines MCA register-field macros, error/IP enums, RAS wrapper structs, bank entry/cache structures, and the SMU callback interface used by `amdgpu_mca.c`. It also declares the public MCA/RAS entry points.

Important symbols are the status-bit extraction macros, `amdgpu_mca_error_type`, and `struct amdgpu_mca_smu_funcs`, which is the backend extension point. Study note: `mca_caches` is sized by `AMDGPU_MCA_ERROR_TYPE_DE`, so only UE and CE caches exist; deferred errors are classified during CE handling, not stored as a third cache.
