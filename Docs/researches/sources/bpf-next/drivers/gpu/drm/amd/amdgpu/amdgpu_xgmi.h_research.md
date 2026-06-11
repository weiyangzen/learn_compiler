# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.h

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.h`
- Header for XGMI hive state, link/bandwidth query APIs, and the per-device `struct amdgpu_xgmi` descriptor stored under `adev->gmc`.
- Important types are `struct amdgpu_hive_info`, `struct amdgpu_pcs_ras_field`, `enum amdgpu_xgmi_bw_mode`, `enum amdgpu_xgmi_bw_unit`, and `struct amdgpu_xgmi_ras`. It exposes public helpers for hive lifetime, topology update, bandwidth/hops, reset-on-init, NPS change requests, and early init.
- Integration role: shared declaration layer between core AMDGPU, PSP/XGMI control, and RAS code. Study note: `DEFINE_FREE(xgmi_put_hive, ...)` enables scoped cleanup of hive refs, so ownership conventions matter when reading callers.
