## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.c`
- Purpose: SMU 14.0.2 backend for AMDGPU power management. It installs a `pptable_funcs` vtable and implements firmware messaging, PPT/OverDrive handling, DPM table construction, sensors/metrics, BACO, reset, PCIe tuning, and SMU-backed I2C.
- Important symbols/config:
  - Static ASIC maps: `smu_v14_0_2_message_map`, `smu_v14_0_2_clk_map`, `smu_v14_0_2_feature_mask_map`, `smu_v14_0_2_table_map`, `smu_v14_0_2_pwr_src_map`, `smu_v14_0_2_workload_map`.
  - Entry point: `smu_v14_0_2_set_ppt_funcs()` fills `smu->ppt_funcs`, maps, driver IF version, and mailbox registers via `smu_v14_0_2_init_msg_ctl()`.
  - Table lifecycle: `smu_v14_0_2_setup_pptable()`, `smu_v14_0_2_tables_init()`, `smu_v14_0_2_init_smc_tables()`.
  - Runtime state: `smu_v14_0_2_set_default_dpm_table()`, `smu_v14_0_2_read_sensor()`, `smu_v14_0_2_get_gpu_metrics()`, `smu_v14_0_2_set_power_profile_mode()`.
  - OverDrive path: `smu_v14_0_2_get_od_setting_limits()`, `smu_v14_0_2_od_edit_dpm_table()`, `smu_v14_0_2_upload_overdrive_table()`.
- Dependencies:
  - Heavily layered on shared SMU14/common helpers such as `smu_v14_0_*`, `smu_cmn_*`, `smu_driver_table_*`, and AMDGPU core structures.
  - Consumes firmware ABI structs from `smu14_driver_if_v14_0.h`, `smu_v14_0_2_pptable.h`, `smu_v14_0_2_ppsmc.h`, plus MP1 register offsets/masks.
  - Integrates with RAS, sysfs sensor ABI, i2c core, IRQ/reset flows, and ATOM/VBIOS-derived boot values.
- Integration role:
  - This is the chip-specific policy/mechanics layer beneath generic SMU code: most exported behavior is wired through `smu_v14_0_2_ppt_funcs`.
  - It translates Linux-facing requests into PMFW messages/tables and normalizes firmware metrics into AMDGPU sensor and `gpu_metrics_v1_3` formats.
- Risks:
  - `smu_v14_0_2_is_mode1_reset_supported()` and `smu_v14_0_2_mode2_reset()` are marked `TODO`; mode1 support currently returns `true` unconditionally while mode2 reset is a stub.
  - `smu_v14_0_2_setup_pptable()` skips setup for SR-IOV VFs, so later consumers must tolerate missing PPT-derived state.
  - OverDrive commit/restore logic relies on partial struct comparison starting at `VoltageOffsetPerZoneBoundary`; intentional, but easy to misread when changing struct layout.
  - `smu_v14_0_2_i2c_xfer()` packs all bytes into a single SMU request; command-count limits and message-direction transitions are subtle ABI constraints.
- Study notes:
  - Read this as three layers: static maps, table/bootstrap setup, then runtime control paths.
  - The DPM and OverDrive code is mostly “policy over shared helpers”; the firmware ABI details live in the table/message structs and bitmaps.
  - Sensor and metrics handling show the unit conversions expected by the AMDGPU user/kernel ABI.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.h`
- Purpose: minimal public declaration for the SMU14.0.2 PPT backend.
- Important symbols/config:
  - `smu_v14_0_2_set_ppt_funcs(struct smu_context *smu)`.
  - Traditional include guard `__SMU_V14_0_2_PPT_H__`.
- Dependencies:
  - Assumes `struct smu_context` is visible from included SMU headers at call sites.
- Integration role:
  - Lets probe/setup code bind the SMU14.0.2 implementation without exposing internal helpers.
- Risks:
  - No local type includes; callers must already include the right SMU headers.
- Study notes:
  - This file exists purely to advertise the backend entry point.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/Makefile`
- Purpose: registers the SMU15 source set with the AMD powerplay build.
- Important symbols/config:
  - `SMU15_MGR = smu_v15_0.o smu_v15_0_0_ppt.o smu_v15_0_8_ppt.o`
  - `AMD_SWSMU_SMU15MGR = $(addprefix $(AMD_SWSMU_PATH)/smu15/,$(SMU15_MGR))`
  - Appends to `AMD_POWERPLAY_FILES`.
- Dependencies:
  - Relies on outer make variables `AMD_SWSMU_PATH` and `AMD_POWERPLAY_FILES`.
- Integration role:
  - Determines that the shared SMU15 layer plus two chip-specific backends are compiled into the DRM/AMDGPU powerplay component.
- Risks:
  - Build membership is manual; adding another SMU15 backend requires editing this list.
- Study notes:
  - Good top-level index for which source files make up the SMU15 stack in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0.c`
- Purpose: shared SMU15 support layer used by multiple SMU15-family backends. It handles firmware/PPT loading, generic table allocation, boot-value extraction, message-based frequency/power control, IRQ registration, BACO, and common reset/event flows.
- Important symbols/config:
  - Firmware/PPT path: `smu_v15_0_init_microcode()`, `smu_v15_0_load_microcode()`, `smu_v15_0_init_pptable_microcode()`, `smu_v15_0_setup_pptable()`, `smu_v15_0_get_pptable_from_firmware()/vbios()`.
  - Common state alloc/free: `smu_v15_0_init_smc_tables()/fini_smc_tables()`, `smu_v15_0_init_power()/fini_power()`.
  - Runtime helpers: `smu_v15_0_get_dpm_ultimate_freq()`, `smu_v15_0_set_soft_freq_limited_range()`, `smu_v15_0_set_performance_level()`, `smu_v15_0_set_power_limit()`.
  - Interrupt/BACO/reset helpers: `smu_v15_0_register_irq_handler()`, `smu_v15_0_wait_for_event()`, `smu_v15_0_baco_*()`.
- Dependencies:
  - AMDGPU firmware loader, ATOM tables, SOC15 register access, IRQ infrastructure, and `smu_cmn_*` message helpers.
  - ABI knowledge of SMU firmware header versions 2.0/2.1 and multiple ATOM firmware/smu_info revisions.
- Integration role:
  - Serves as the reusable “base class” for SMU15 backends; chip-specific files delegate to these helpers for common mechanics.
  - Bridges VBIOS/firmware metadata into `smu_table.boot_values` and generic AMDGPU power-management state.
- Risks:
  - `smu_v15_0_load_microcode()` only assigns `mp1_fw_flags` inside the `smu->is_apu` branch but tests it unconditionally afterward; on non-APU paths this is fragile.
  - `smu_v15_0_fini_smc_tables()` frees `user_overdrive_table` nowhere in this visible code even though init allocates it.
  - `smu_v15_0_set_irq_state()` has a misspelled parameter name `tyep`; harmless but signals low polish in this path.
- Study notes:
  - This file is the shared control plane; chip files mainly provide message maps, table layouts, and policy decisions on top of it.
  - The boot-value parsing switch is a useful reference for ATOM revision handling.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.c`
- Purpose: SMU15.0.0 APU-oriented backend. It defines the PMFW message/table/feature mapping, local metrics/DPM-table handling, watermark programming, manual OD for GFX, and the chip-specific `pptable_funcs`.
- Important symbols/config:
  - Static maps: `smu_v15_0_0_message_map`, `smu_v15_0_0_feature_mask_map`, `smu_v15_0_0_table_map`.
  - Table logic: `smu_v15_0_0_init_smc_tables()`, `smu_v15_0_0_update_table()`, `smu_v15_0_0_set_default_dpm_tables()`.
  - Metrics/sensors: `smu_v15_0_0_get_metrics_table()`, `smu_v15_0_0_get_smu_metrics_data()`, `smu_v15_0_0_read_sensor()`, `smu_v15_0_0_get_gpu_metrics()`.
  - DPM control: `smu_v15_0_0_emit_clk_levels()`, `smu_v15_0_0_force_clk_levels()`, `smu_v15_0_common_set_performance_level()`, `smu_v15_0_od_edit_dpm_table()`.
  - Entry point: `smu_v15_0_0_set_ppt_funcs()`.
- Dependencies:
  - Reuses many generic SMU15 helpers from `smu_v15_0.c`.
  - Depends on SMU15.0.0 PMFW ABI headers (`smu15_driver_if_v15_0_0.h`, `smu_v15_0_0_ppsmc.h`, `smu_v15_0_0_pmfw.h`).
- Integration role:
  - Supplies the chip-specific wiring for an APU PMFW that uses DRAM table transfers and a simpler metrics model than the datacenter-style 15.0.8 backend.
  - Sets `smu->is_apu = true`, which affects shared-layer firmware and power-message behavior.
- Risks:
  - Several “common” wrappers ignore return values from their inner helpers and always return `0` (`smu_v15_0_common_get_dpm_freq_by_index`, `smu_v15_0_common_get_dpm_ultimate_freq`, `smu_v15_0_common_get_dpm_level_count`, `smu_v15_0_common_set_fine_grain_gfx_freq_parameters`, `smu_v15_0_common_get_dpm_table`).
  - `smu_v15_0_0_get_smu_metrics_data()` hardcodes `METRICS_AVERAGE_DCLK` and voltage sensors to `0`, so ABI consumers get placeholders rather than true telemetry.
  - `smu_v15_0_0_clk_dpm_is_enabled()` maps both `UCLK` and `FCLK` to the same feature bit, which is intentional only if firmware couples them.
- Study notes:
  - The backend is compact because it leans on the shared SMU15 file for most generic behavior.
  - The message control block here uses a 3-argument mailbox, unlike SMU14 and SMU15.0.8.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.h`
- Purpose: declaration header for the SMU15.0.0 backend entry point.
- Important symbols/config:
  - `smu_v15_0_0_set_ppt_funcs(struct smu_context *smu)`.
  - Include guard `__SMU_V15_0_0_PPT_H__`.
- Dependencies:
  - Same pattern as the SMU14 header: requires caller-visible `struct smu_context`.
- Integration role:
  - Public hook used to bind this backend during device/IP selection.
- Risks:
  - None beyond the intentionally minimal surface.
- Study notes:
  - Header is intentionally thin; all behavior lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.c`
- Purpose: SMU15.0.8 backend for a newer, more telemetry-heavy device class. It builds a synthetic driver PPT from static metrics, manages cached runtime/system metrics, exposes custom GPU/baseboard temp metrics, implements PMFW power/DPM controls, and registers MP1 interrupt handling.
- Important symbols/config:
  - Static maps: `smu_v15_0_8_message_map`, `smu_v15_0_8_clk_map`, `smu_v15_0_8_feature_mask_map`, `smu_v15_0_8_table_map`.
  - Table/bootstrap: `smu_v15_0_8_tables_init()`, `smu_v15_0_8_set_driver_pptable()`, `smu_v15_0_8_set_default_dpm_table()`, `smu_v15_0_8_set_dpm_table()`.
  - Metrics paths: `smu_v15_0_8_get_metrics_table_internal()`, `smu_v15_0_8_get_system_metrics_table()`, `smu_v15_0_8_get_gpu_metrics()`, `smu_v15_0_8_get_pm_metrics()`, `smu_v15_0_8_get_temp_metrics()`.
  - Control paths: `smu_v15_0_8_set_power_limit()/get_ppt_limit()`, `smu_v15_0_8_set_soft_freq_limited_range()`, `smu_v15_0_8_od_edit_dpm_table()`, `smu_v15_0_8_mode2_reset()`, `smu_v15_0_8_register_irq_handler()`.
  - Entry point: `smu_v15_0_8_set_ppt_funcs()`, which also installs `smu_temp.temp_funcs`.
- Dependencies:
  - Builds on the shared SMU15 helpers plus 15.0.8-specific PMFW/driver-if headers, MP1 regs, XGMI helpers, FRU support, UID infrastructure, and table-cache helpers.
  - Depends on `driver_table` VRAM copies and HDP invalidation for metrics transfer.
- Integration role:
  - This backend is more self-contained than 15.0.0: it fabricates `PPTable_t` values from firmware metrics instead of parsing a conventional PPT blob, and it adds extra exported metrics streams for board temperatures and PMFW metrics.
- Risks:
  - `smu_v15_0_8_setup_pptable()` is a placeholder with a `TODO`; `thermal_controller_type` is forced to `0` and conventional PPT acquisition is absent.
  - `smu_v15_0_8_get_enabled_mask()` comment mentions 128-bit features, but the implementation requests only two out args and converts only the default-width subset.
  - `mid_mask` is initialized from `adev->aid_mask`, not a distinct MID mask, which may be intentional or a visible bug.
  - `smu_v15_0_8_fini_smc_tables()` delegates to `smu_v15_0_fini_smc_tables()`, so lifetime assumptions depend on the shared free logic.
- Study notes:
  - Key idea: “PPT from static metrics, live telemetry from metrics tables.” That pattern explains much of the file structure.
  - The Q10 fixed-point helpers (`SMUQ10_*`) are central to unit conversion and worth tracking through every sensor/metrics path.

