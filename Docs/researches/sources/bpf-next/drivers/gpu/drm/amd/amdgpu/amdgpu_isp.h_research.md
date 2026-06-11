# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_isp.h`
Declares the ISP-specific state carried in `adev->isp`: function table, MFD resources, platform data, firmware pointer, and PM domain. It also exposes the two supported `amdgpu_ip_block_version` descriptors.

This header is the contract between generic IP management and ISP-version backends (`isp_v4_1_0`, `isp_v4_1_1`). Important configuration is `ISP_REGS_OFFSET_END` and the very small `isp_funcs` surface: only lifecycle hooks are modeled here. Study note: most operational detail is deferred to versioned backend files not shown in this subset.
