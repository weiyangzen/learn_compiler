# Chunk Research: chunk_18b6a83be092_0002

Source: `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`
Line range: 7998-8155

## Scope

This chunk is the tail of the Southern Islands legacy DPM implementation. It completes `si_dpm_early_init()`, defines helpers for power-state equality and sensor reads, exports the SI SMU IP block descriptor, wires the legacy `amd_pm_funcs` callback table, and installs thermal IRQ callbacks into `adev->pm.dpm.thermal.irq`.

## APIs and Symbols

- `si_dpm_early_init()` tail stores `adev` as `adev->powerplay.pp_handle`, points `adev->powerplay.pp_funcs` at `si_dpm_funcs` just before this chunk, calls `si_dpm_set_irq_funcs(adev)`, and returns success.
- `si_are_power_levels_equal()` compares two `struct rv7xx_pl` entries by `mclk`, `sclk`, `pcie_gen`, `vddc`, and `vddci`. It ignores `flags`.
- `si_check_state_equal()` implements `amd_pm_funcs.check_state_equal`. It casts opaque handles to `struct amdgpu_device` and `struct amdgpu_ps`, extracts SI-private state through `si_get_ps()`, compares performance-level counts and each level, then compares UVD (`vclk`, `dclk`) and VCE (`evclk`, `ecclk`) clocks as tie breakers.
- `si_dpm_read_sensor()` implements `amd_pm_funcs.read_sensor` for `AMDGPU_PP_SENSOR_GFX_SCLK`, `AMDGPU_PP_SENSOR_GFX_MCLK`, and `AMDGPU_PP_SENSOR_GPU_TEMP`. It reports current SCLK/MCLK from `eg_pi->current_rps` using the hardware current-state index read from `mmTARGET_AND_CURRENT_PROFILE_INDEX`; temperature comes from `si_dpm_get_temp(adev)`.
- `si_dpm_ip_funcs` is the `struct amd_ip_funcs` vtable for the SMU/DPM IP block lifecycle: early/late init, software and hardware init/fini, suspend/resume, idle checks, and clock/power gating state callbacks.
- `si_smu_ip_block` is the exported `struct amdgpu_ip_block_version` with type `AMD_IP_BLOCK_TYPE_SMC`, version `6.0.0`, and `.funcs = &si_dpm_ip_funcs`.
- `si_dpm_funcs` is the SI legacy power-management callback table installed into `adev->powerplay.pp_funcs`; it exposes power-state transitions, display-change notification, clock queries, debugfs printing, forced performance level, vblank test, fan controls, state equality, VCE clock-state lookup, sensor reads, and legacy clock recomputation.
- `si_dpm_irq_funcs` and `si_dpm_set_irq_funcs()` bind thermal IRQ `.set` and `.process` callbacks to `adev->pm.dpm.thermal.irq`.

## Control Flow

- Early init finishes by making `adev` the powerplay handle, registering thermal IRQ functions, and returning `0`.
- Equality checking first validates `adev`, current/requested power-state pointers, and output pointer. Invalid input returns `-EINVAL`.
- `si_check_state_equal()` converts both `struct amdgpu_ps` objects to `struct si_ps`. If the current SI-private state is missing, it logs with `printk()`, stores `false`, and returns success. Otherwise, it short-circuits to `false` on a level-count mismatch or the first unequal performance-level entry.
- If every performance level matches, state equality is decided by matching UVD and VCE media clocks on the outer `struct amdgpu_ps`.
- Sensor reads first compute `pl_index` from the current-state bits of `mmTARGET_AND_CURRENT_PROFILE_INDEX`, then require the caller-provided size to be at least 4 bytes.
- SCLK and MCLK sensor cases return `-EINVAL` if `pl_index` is outside `ps->performance_level_count`; otherwise they write one `uint32_t`, set `*size = 4`, and return success.
- GPU temperature writes the value returned by `si_dpm_get_temp()`, sets `*size = 4`, and returns success. Unsupported sensor IDs return `-EOPNOTSUPP`.
- The exported function tables are passive data until the AMDGPU IP-block registration and power-management wrapper paths call through them.

## State and Side Effects

- `adev->powerplay.pp_handle` and, from the immediately preceding line, `adev->powerplay.pp_funcs` establish SI DPM as the active powerplay backend for legacy wrappers such as `amdgpu_dpm_read_sensor()` and the legacy DPM state machine.
- `si_dpm_set_irq_funcs()` mutates `adev->pm.dpm.thermal.irq.num_types` to `AMDGPU_THERMAL_IRQ_LAST` and sets `.funcs` to `si_dpm_irq_funcs`.
- `si_check_state_equal()` writes through `bool *equal`; it does not mutate the power states themselves.
- `si_dpm_read_sensor()` reads SMU/MMIO state via `RREG32(mmTARGET_AND_CURRENT_PROFILE_INDEX)` and may read thermal hardware through `si_dpm_get_temp()`. It writes the sensor output buffer and updates the size field.
- `si_smu_ip_block` is externally visible through `si_dpm.h` and is added from SI ASIC setup code for Tahiti, Pitcairn, Verde, Oland, and Hainan paths.

## Dependencies

- Depends on `struct rv7xx_pl`, `struct si_ps`, `struct evergreen_power_info`, and `NISLANDS_MAX_SMC_PERFORMANCE_LEVELS_PER_SWSTATE` from `si_dpm.h`.
- Depends on `si_get_ps()` to unwrap `amdgpu_ps.ps_priv` as SI-private power-state data.
- Depends on `evergreen_get_pi(adev)` returning DPM-private state with a valid `current_rps` for sensor reads.
- Depends on SMU6 register definitions for `mmTARGET_AND_CURRENT_PROFILE_INDEX`, `TARGET_AND_CURRENT_PROFILE_INDEX__CURRENT_STATE_INDEX_MASK`, and `TARGET_AND_CURRENT_PROFILE_INDEX__CURRENT_STATE_INDEX__SHIFT`.
- Depends on the generic AMD PM interfaces in `kgd_pp_interface.h`, especially `struct amd_pm_funcs`, `enum amd_pp_sensors`, and `struct amd_ip_funcs`.
- Depends on many callbacks defined earlier in this source file, including `si_dpm_pre_set_power_state()`, `si_dpm_set_power_state()`, `si_dpm_hw_init()`, `si_dpm_get_sclk()`, fan-control helpers, thermal IRQ handlers, and others.
- Depends on shared helpers outside this file: `amdgpu_get_vce_clock_state()` and `amdgpu_legacy_dpm_compute_clocks()`.
- Depends on AMDGPU device IP-block registration code, which adds `si_smu_ip_block` from `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`.

## Risks and Edge Cases

- `si_check_state_equal()` validates `si_cps` but does not explicitly validate `si_rps`; a requested state with missing `ps_priv` would be dereferenced through `si_rps->performance_level_count`.
- `si_are_power_levels_equal()` ignores `struct rv7xx_pl.flags`; if flags affect behavior in another chunk, two levels can compare equal here despite different flag state.
- `si_dpm_read_sensor()` assumes `handle`, `value`, and `size` are valid. Generic `amdgpu_dpm_read_sensor()` checks `data` and `size`, but direct calls to this static callback would not be protected against null `handle` or null `size`.
- `si_dpm_read_sensor()` assumes `eg_pi`, `ps`, and `ps->performance_level_count` are initialized. If sensor access occurs before DPM state setup or after teardown, the chunk has no local guard.
- SCLK/MCLK readings are table-derived from the current performance-level index, not measured hardware clock counters. If firmware state and driver `current_rps` diverge, reported clocks can be stale or invalid.
- The `pl_index` bounds check protects the performance-level array for SCLK/MCLK but unsupported or invalid current-state bits still turn into `-EINVAL`, which callers must tolerate.
- The IP and PM function tables are tightly coupled to callbacks defined across the oversized file. Signature or semantic changes in those callbacks can silently affect external AMDGPU PM behavior because dispatch is table-driven.

## Unresolved Cross-Chunk References

- The start of `si_dpm_early_init()` is just before this range and contains the assignment of `adev->powerplay.pp_funcs = &si_dpm_funcs`; this chunk only shows the final handle/IRQ setup and return.
- `si_get_ps()`, `evergreen_get_pi()`, `si_dpm_get_temp()`, and all callback implementations referenced by `si_dpm_ip_funcs` and `si_dpm_funcs` are outside this chunk and need their own chunk reports for full behavior.
- The legacy DPM state-machine caller in `legacy_dpm.c` determines when `check_state_equal`, `set_power_state`, and `post_set_power_state` are invoked; this chunk only supplies the SI-specific callback.
- The generic sensor call sites in `amdgpu_dpm.c`, `amdgpu_pm.c`, `amdgpu_kms.c`, and debugfs code determine expected units and error handling for `si_dpm_read_sensor()`.
- The thermal interrupt handlers `si_dpm_set_interrupt_state()` and `si_dpm_process_interrupt()` are assigned here but implemented earlier, so the actual IRQ enable/processing behavior is cross-chunk.
