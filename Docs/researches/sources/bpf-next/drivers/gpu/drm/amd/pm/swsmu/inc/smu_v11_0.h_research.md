# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0.h`
Purpose: shared SMU v11 interface and context definitions for driver-side power/DPM handling. Important symbols are register/aperture constants, `smu11_thermal_policy`, DPM/power context structs, and the large set of `smu_v11_0_*` function prototypes; dependency is `amdgpu_smu.h` for core SMU types. Integration role is the v11 service boundary that ASIC-specific PPT code calls into; risks are version-specific assumptions baked into common helpers and the conditional prototype exposure controlled by `SWSMU_CODE_LAYER_L2/L3`.
