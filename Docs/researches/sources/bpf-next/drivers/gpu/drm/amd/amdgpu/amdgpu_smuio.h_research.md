# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_smuio.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_smuio.h`
Purpose: declares SMUIO service hooks for ROM access, clock-gating state, package/socket/die identity, topology capability queries, and a GPU clock counter. Important symbols are `enum amdgpu_pkg_type`, `struct amdgpu_smuio_mcm_config_info`, `struct amdgpu_smuio_funcs`, and `struct amdgpu_smuio`. Integration role: this header is a pure vtable/schema used by ASIC-specific SMUIO backends. Study note: no implementation is shown, so this file is best read as capability surface rather than behavior.
