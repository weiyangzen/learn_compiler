# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/Kconfig

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/Kconfig`
Main AMDGPU config file: `DRM_AMDGPU` depends on `DRM && PCI && !UML`, selects a broad helper stack (DRM client/display/KMS/TTM/buddy/suballoc/exec, power, hwmon, I2C, ACPI video pieces, etc.), and documents module-parameter coexistence with `radeon` for SI/CIK generations. Additional toggles cover SI/CIK support, always-on userptr write support (`HMM_MIRROR`/`MMU_NOTIFIER`), ISP IP, amdgpu-local `-Werror`, GCOV profiling, and it sources ACP/display/KFD sub-Kconfigs. Integration role is the top-level feature matrix for the AMDGPU driver family; risks are the large `select` fan-out and generation-specific dual-driver semantics. Study notes: this file is where DRM-side allocator/helper dependencies become mandatory for AMDGPU, including `DRM_BUDDY` and the ACP subtree.
