# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ip.h`
Defines the IP abstraction types used throughout the driver: `amd_hw_ip_block_type`, `amdgpu_ip_map_info`, `amdgpu_ip_block_status`, `amdgpu_ip_block_version`, and `amdgpu_ip_block`. It also provides packed IP version macros such as `IP_VERSION()` and extraction helpers.

This header is the ABI between core device management and per-IP implementations. Important configuration points are `HWIP_MAX_INSTANCE=48`, the `VCN_HWIP/UVD_HWIP/JPEG_HWIP` aliasing, and the `logical_to_dev_*` callback hooks. Study note: `AMDGPU_MAX_IP_NUM` is tied to `AMD_IP_BLOCK_TYPE_NUM`, so enum growth elsewhere affects storage sizing here.
