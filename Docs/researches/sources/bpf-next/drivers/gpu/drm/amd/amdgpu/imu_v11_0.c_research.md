# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`
- Purpose: Graphics 11.x IMU support for firmware loading, SRAM microcode transfer, boot/start sequencing, and programming IMU RLC RAM “golden” register tables.
- Important symbols/config: `MODULE_FIRMWARE(...)` entries enumerate expected blobs; `imu_v11_0_init_microcode`, `imu_v11_0_load_microcode`, `imu_v11_0_setup`, `imu_v11_0_start`; large `imu_rlc_ram_golden_11` and `_11_0_2` tables; exported function table `gfx_v11_0_imu_funcs`.
- Dependencies/integration: depends on amdgpu firmware helpers, DPM hook `amdgpu_dpm_set_gfx_power_up_by_imu`, GC register headers, and `imu_v11_0_3_program_rlc_ram` for IP 11.0.3. Integrates through `struct amdgpu_imu_funcs`.
- Risks: firmware/header parsing is ABI-sensitive; direct register streaming to IMU IRAM/DRAM assumes exact layout from `imu_firmware_header_v1_0`; the per-IP RLC RAM tables are large, hardware-specific, and brittle. `BUG()` in unsupported IP cases is a hard failure path.
- Study notes: split analysis into two layers: firmware lifecycle (`init/load/start`) and RLC RAM programming. `program_imu_rlc_ram` rewrites some entries dynamically from `adev->gmc`, so not every table value is literal.
