# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c`
- Purpose: gfx12.0 IMU support, including firmware load/start and a newer RLC RAM programming path that can remap register encodings for IMU transfer RAM.
- Important symbols/config: `TRANSFER_RAM_MASK`; firmware functions mirroring v11; `imu_rlc_ram_golden_12_0_1`; old writer `program_imu_rlc_ram_old`; new helpers `imu_v12_0_grbm_gfx_index_remap`, `imu_v12_init_gfxhub_settings`, `program_imu_rlc_ram`; exported `gfx_v12_0_imu_funcs`.
- Dependencies/integration: adds MMHUB register reads to mirror GFXHUB/MMHUB VM settings into IMU RAM programming; still uses shared firmware header format and DPM hook.
- Risks: `imu_v12_0_program_rlc_ram` currently initializes `r = -EINVAL`, `data = NULL`, `size = 0`, so the “new” table path is effectively disabled and it always falls back to the old golden table. That looks intentional-but-incomplete and is the main maintenance hazard visible here.
- Study notes: the interesting part is the format transition from structured golden entries to flat `u32` triples plus remapping logic. Also note the explicit synchronization of VM aperture registers from MMHUB rather than static constants.
