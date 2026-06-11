# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_imu.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_imu.h`
- Purpose: header-only interface for the IMU block and related RLC RAM golden programming metadata.
- Important symbols/configuration: `enum imu_work_mode`, `struct amdgpu_imu_funcs`, `struct imu_rlc_ram_golden`, and `IMU_RLC_RAM_GOLDEN_VALUE`.
- Dependencies: uses `struct amdgpu_device`; implementations are outside this subset.
- Integration role: defines the per-ASIC callback surface for IMU microcode init/load/start and compute-partition switching.
- Risks: purely callback-driven, so missing implementations would surface at runtime; partition-switch support here overlaps conceptually with XCP/GFX partition code and needs consistent coordination elsewhere.
- Study notes: this file mainly signals that compute partition changes may involve IMU firmware, not just GFX sysfs logic.
