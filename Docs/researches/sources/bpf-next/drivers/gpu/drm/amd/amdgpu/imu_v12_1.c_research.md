# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
- Purpose: early gfx12.1 IMU support focused on microcode loading across multiple XCCs and compute-partition switching hooks.
- Important symbols/config: `MODULE_FIRMWARE("amdgpu/gc_12_1_0_imu.bin")`; `imu_v12_1_xcc_load_microcode` writes IMU IRAM/DRAM per `xcc_id`; `imu_v12_1_switch_compute_partition` calls `psp_spatial_partition`; exported `gfx_v12_1_imu_funcs`.
- Dependencies/integration: depends on `NUM_XCC`, `GET_INST(GC, xcc_id)`, PSP spatial partitioning, and shared firmware parsing helpers. Unlike v11/v12.0, this file does not expose setup/start/RLC programming hooks in the function table.
- Risks: several pieces are stubbed or partial: `imu_v12_1_init_mcm_addr_lut` is TODO, compute partitioning assumes PSP support path, and there is no visible IMU startup sequence here. That suggests integration is incomplete or delegated elsewhere.
- Study notes: key architectural shift is multi-XCC awareness. Track how `adev->gfx.num_xcc_per_xcp` and `adev->gfx.xcc_mask` flow into partition management.
