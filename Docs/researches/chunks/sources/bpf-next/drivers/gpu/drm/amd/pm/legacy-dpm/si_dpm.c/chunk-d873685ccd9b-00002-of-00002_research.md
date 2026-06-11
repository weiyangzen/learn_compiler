## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`

Partial view of the Southern Islands legacy DPM implementation, focused on registration of power-management callbacks, power-state equality, sensor reads, and thermal IRQ wiring.

Purpose:
This chunk exposes the integration surface between SI DPM and the AMDGPU power-management/IP block framework. It assigns DPM operations through `amd_pm_funcs`, exposes an SMC IP block descriptor, provides runtime sensor reads for clocks/temperature, and registers thermal interrupt handlers.

Important symbols/configuration:
- `si_are_power_levels_equal(...)`: compares two `rv7xx_pl` performance levels by `mclk`, `sclk`, `pcie_gen`, `vddc`, and `vddci`.
- `si_check_state_equal(...)`: compares requested/current `amdgpu_ps` states via SI-specific `si_ps` performance levels, then uses UVD-related clocks `vclk`, `dclk`, `evclk`, and `ecclk` as tie-breakers.
- `si_dpm_read_sensor(...)`: handles:
  - `AMDGPU_PP_SENSOR_GFX_SCLK`
  - `AMDGPU_PP_SENSOR_GFX_MCLK`
  - `AMDGPU_PP_SENSOR_GPU_TEMP`
- `si_dpm_ip_funcs`: AMD IP lifecycle callbacks for DPM: init/fini, suspend/resume, idle checks, clockgating, powergating.
- `si_smu_ip_block`: declares this block as `AMD_IP_BLOCK_TYPE_SMC`, version `6.0.0`.
- `si_dpm_funcs`: legacy power-management function table, including power-state transitions, clock queries, fan control, VCE clock-state lookup, sensor reads, and clock computation.
- `si_dpm_irq_funcs` / `si_dpm_set_irq_funcs(...)`: bind thermal IRQ `set` and `process` handlers.

Dependencies:
- AMDGPU core types: `struct amdgpu_device`, `struct amdgpu_ps`, `struct amdgpu_ip_block_version`.
- Legacy DPM types/helpers: `struct evergreen_power_info`, `evergreen_get_pi`, `struct si_ps`, `si_get_ps`.
- Register access and SI register definitions: `RREG32(mmTARGET_AND_CURRENT_PROFILE_INDEX)` and `TARGET_AND_CURRENT_PROFILE_INDEX` masks/shifts.
- Error conventions: `-EINVAL`, `-EOPNOTSUPP`.
- External callbacks referenced but not defined in this chunk, such as `si_dpm_hw_init`, `si_dpm_get_temp`, `si_dpm_set_power_state`, fan-control functions, and interrupt handlers.

Integration role:
This code is mostly glue between the hardware-specific SI DPM implementation and generic AMDGPU PM/IP frameworks. `si_dpm_funcs` is the main PM vtable used by higher-level powerplay/legacy DPM code, while `si_dpm_ip_funcs` lets the SI DPM block participate in the driver IP lifecycle. Sensor reads map current hardware profile index state into values from the current runtime power state.

Risks:
- `si_check_state_equal` validates `si_cps` but does not explicitly check `si_rps` before dereferencing it.
- `si_dpm_read_sensor` assumes `size` is non-null before `*size < 4`; this chunk does not show caller guarantees.
- `si_dpm_read_sensor` assumes `ps` is valid after `si_get_ps(rps)`; no null check is visible.
- Sensor clock values are taken from the current runtime power-state table using the hardware current profile index; invalid or stale state tables could produce errors or incorrect readings.
- `printk("si_cps is NULL\n")` is a raw kernel log call without rate limiting or device context in this visible code.

Study notes:
- The SI DPM layer models each power state as multiple performance levels, and equality is strict across clocks, PCIe generation, and voltages.
- UVD/video clocks are not part of `rv7xx_pl`, so `si_check_state_equal` checks them separately after performance levels match.
- The current performance level is read from `mmTARGET_AND_CURRENT_PROFILE_INDEX`, then used as an index into `ps->performance_levels`.
- This chunk is callback-heavy; understanding runtime behavior requires following the function pointers registered in `si_dpm_funcs` and `si_dpm_ip_funcs`.
