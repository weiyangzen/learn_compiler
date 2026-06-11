# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smu_v11_0_i2c.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smu_v11_0_i2c.c`
Purpose: exposes an SMU-owned DesignWare-style I2C controller as a Linux `i2c_adapter`, including controller init/fini, bus arbitration through SMU messages, transmit/receive paths, clock-gating control, and Linux adapter glue.  
Important symbols/configuration: software error codes (`I2C_*`), `I2C_X_RESTART`, timing constants (`T_I2C_POLL_US`, `I2C_MAX_T_POLL_COUNT`), low-level helpers (`smu_v11_0_i2c_enable`, `*_configure`, `*_transmit`, `*_receive`), `smu_v11_0_i2c_xfer()`, and adapter registration in `smu_v11_0_i2c_control_init()`.  
Dependencies/integration role: depends on SOC15 SMUIO register access macros, Linux I2C core, SMU DPM bus-access messages (`amdgpu_dpm_smu_i2c_bus_access`), and per-device state in `adev->pm.smu_i2c[]`.  
Risks/study notes: controller ownership is shared with SMU firmware, so lock/unlock semantics matter; STOP/RESTART behavior is explicitly managed across `i2c_msg` arrays, timeouts are jiffies-based rather than interrupt-driven, and clock gating is intentionally not restored in `fini()` because it reportedly breaks later SMU traffic.
