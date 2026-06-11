# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reg_access.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reg_access.h`
Purpose: declares the register-access abstraction layer and the `adev->reg` sub-structures that backend IP blocks populate. Important symbols are the function-pointer typedefs (`amdgpu_rreg_t`, `amdgpu_wreg_t`, `*_ext`, `*_64`, block variants), container structs `amdgpu_reg_ind`, `amdgpu_reg_ind_blk`, `amdgpu_reg_pcie_ind`, `amdgpu_reg_smn_ext`, and the top-level `amdgpu_reg_access`. Integration role: this header is the contract between generic register helpers and ASIC/NBIO-specific implementations, including SMN base computation and indirect PCIe port access. Study note: read it alongside `amdgpu_reg_access.c` to map each public helper to the backing function pointer and locking discipline.
