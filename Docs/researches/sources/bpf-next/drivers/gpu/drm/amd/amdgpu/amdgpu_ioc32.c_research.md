# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ioc32.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ioc32.c`
- Purpose: 32-bit compat ioctl shim for AMDGPU DRM KMS.
- Important symbols/configuration: `amdgpu_kms_compat_ioctl`, which routes core DRM ioctls to `drm_compat_ioctl` and AMDGPU-private commands to `amdgpu_drm_ioctl`.
- Dependencies: Linux compat layer, DRM ioctl numbering, and AMDGPU’s primary ioctl handler.
- Integration role: ensures 32-bit userspace can issue ioctls correctly on compat kernels without duplicating AMDGPU command decoding.
- Risks: intentionally thin; correctness depends entirely on the command-number boundary (`DRM_COMMAND_BASE`) and on `amdgpu_drm_ioctl` handling compat payloads appropriately.
- Study notes: this file is a dispatch gate, not a translation layer with per-ioctl structure rewriting in the visible code.
