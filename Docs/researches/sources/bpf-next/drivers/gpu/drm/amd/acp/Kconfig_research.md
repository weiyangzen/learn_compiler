# Research: sources/bpf-next/drivers/gpu/drm/amd/acp/Kconfig

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/acp/Kconfig`
AMDGPU sub-menu option for ACP (Audio CoProcessor) support: `DRM_AMD_ACP` is a bool under `DRM_AMDGPU`, selecting `MFD_CORE` and PM generic domains when power management is enabled. Its visible purpose is to wire ACP IP into amdgpu for I2S-based audio on supported APUs. Integration role is subordinate feature enablement inside the AMDGPU stack. Risk is low in the file itself; the interesting part is that ACP support is entirely conditional on the parent DRM_AMDGPU config.
