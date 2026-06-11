## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.h`
- Purpose: Aldebaran-specific header for power-play/DPM table shapes used by the SMU13 power management path.
- Important symbols: `ALDEBARAN_UMD_PSTATE_*` hardcode default UMD pstate levels; `MAX_DPM_NUMBER` and `ALDEBARAN_MAX_PCIE_CONF` bound table sizes; `aldebaran_dpm_level`, `aldebaran_dpm_state`, `aldebaran_single_dpm_table`, `aldebaran_pcie_table`, and `aldebaran_dpm_table` define the in-memory layout the driver uses for clock/PCIe state tracking.
- Dependencies: relies on kernel scalar types and `bool`; exports `aldebaran_set_ppt_funcs(struct smu_context *smu)` for the runtime function-table hookup.
- Integration role: this is a data-contract header for Aldebaran PPT/DPM handling, not logic; other C files populate these structures and install Aldebaran-specific `ppt_funcs`.
- Risks/study notes: fixed-size arrays mean callers must respect hardware-reported counts; `soft_*` vs `hard_*` levels are split explicitly in `aldebaran_dpm_state`; only two PCIe configurations are modeled here, so any broader firmware capability would need translation elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0.c`
- Purpose: common SMU13 utility layer shared by multiple ASIC-specific backends. It centralizes firmware loading, PPT table selection, SMU table allocation, VBIOS boot-value parsing, SMC messaging helpers, DPM/fan/power controls, interrupt handling, BACO/reset flows, and generic OD/manual clock-limit logic.
- Important symbols/configuration: `MODULE_FIRMWARE(...)` declares supported PMFW blobs; `pmfw_decoded_link_speed`/`pmfw_decoded_link_width` and PCIe register constants support live link-state reads; `smu_v13_0_init_*`, `setup_pptable`, `init_smc_tables`, `get_vbios_bootup_values`, `set_allowed_mask`, `set_performance_level`, `od_edit_dpm_table`, `mode1_reset`, and `init_msg_ctl` are the core reusable entry points.
- Dependencies: heavily tied to `amdgpu`, ATOM BIOS helpers, `smu_cmn` message/table helpers, SOC15 register accessors, firmware header structs, IRQ infrastructure, and per-ASIC message/clock/workload mappings supplied by later `*_ppt.c` files.
- Integration role: ASIC-specific `ppt_funcs` tables wire many of these functions directly, so this file is the generic implementation substrate for SMU13 families rather than a standalone backend.
- Risks: behavior is highly version-gated by `amdgpu_ip_version`; many paths silently no-op when features or firmware modes are absent; resource teardown is manual and spread across many pointers; unit conversions vary (`10khz`, `MHz`, `Khz`, raw SMC payloads); in the visible snippet, `smu_v13_0_get_current_pcie_link_speed()` references `link_speed[]`, but only `pmfw_decoded_link_speed[]` is visible here, so that dependency is unresolved in this subset.
- Study notes: trace flow as `firmware load -> pptable source selection -> smc table alloc -> boot values -> feature mask -> runtime controls`; `set_performance_level()` is the main policy fan-out for common clock domains; `irq_process()` is the best summary of thermal/ACDC/event integration.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- Purpose: discrete-GPU SMU13.0.0/13.0.10 backend. It binds the common SMU13 helpers to the exact PMFW ABI, table formats, overdrive behavior, I2C bridge, power-profile controls, ECC exposure, and reset semantics for this family.
- Important symbols/configuration: `smu_v13_0_0_message_map`, `smu_v13_0_0_clk_map`, `smu_v13_0_0_feature_mask_map`, `smu_v13_0_0_table_map`, `smu_v13_0_0_pwr_src_map`, and `smu_v13_0_0_workload_map` are the key ABI glue; `smu_v13_0_0_setup_pptable()` pulls combo PPT from PMFW and appends board data from VBIOS; `smu_v13_0_0_get_smu_metrics_data()` and `smu_v13_0_0_get_gpu_metrics()` define most user-visible telemetry; `smu_v13_0_0_od_edit_dpm_table()` implements the full OD sysfs policy surface.
- Dependencies: relies on SMU13 PMFW schema headers (`driver_if`, `pptable`, `ppsmc`), `smu_v13_0.c` common helpers, ATOM BIOS access, RAS helpers, and Linux I2C core. The I2C path marshals transactions through `SMU_TABLE_I2C_COMMANDS`.
- Integration role: `smu_v13_0_0_set_ppt_funcs()` installs this backend into `smu_context`, selecting the message/feature/table maps and the large `ppt_funcs` vtable that the rest of amdgpu power management calls through.
- Risks: OD state is complex and stateful across boot/suspend/user tables; many capabilities are firmware-version gated; custom power-profile parameters are positional and easy to misuse; power-limit handling mixes direct SMC limits with OD percentage override logic; I2C transfer packing assumes PMFW command limits and restart/stop semantics are encoded correctly.
- Study notes: start with `smu_v13_0_0_ppt_funcs` to see the public surface, then read `setup_pptable`, `tables_init`, `set_default_dpm_table`, metrics readers, OD handlers, and finally reset/I2C/ECC helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.h`
- Purpose: minimal declaration header for the SMU13.0.0 PPT backend.
- Important symbols: `smu_v13_0_0_set_ppt_funcs(struct smu_context *smu)`.
- Dependencies: requires `struct smu_context` from surrounding SMU headers.
- Integration role: used by probing/dispatch code to install the correct backend implementation.
- Risks/study notes: no data definitions here; all behavior lives in the paired `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_12_ppt.c`
- Purpose: SMU13.0.12 server/HPC-oriented support layer, extending the shared SMU13.0.6-style backend with newer PMFW feature/message maps, static/system metrics handling, XGMI metadata, FRU extraction, board/system temperature metrics, NPM/system power metrics, and RAS EEPROM accessors.
- Important symbols/configuration: `smu_v13_0_12_feature_mask_map` and `smu_v13_0_12_message_map` define the PMFW ABI; `smu_v13_0_12_setup_driver_pptable()` synthesizes a driver-side PPT from static metrics instead of a traditional board PPTable source; `smu_v13_0_12_get_system_metrics_table()`, `smu_v13_0_12_get_temp_metrics()`, `smu_v13_0_12_get_xcp_metrics()`, and `smu_v13_0_12_get_gpu_metrics()` define the exported telemetry path; `smu_v13_0_12_ras_smu_drv` exposes bad-page/RAS table operations.
- Dependencies: depends on `smu_v13_0_6_*` helpers and capability checks, PMFW schema headers, XGMI helpers, FRU EEPROM support, RAS infrastructure, and cacheable SMU tables/driver tables.
- Integration role: this file is an augmentation layer for newer data-center parts where PMFW tables are richer and multi-instance telemetry matters; it feeds amdgpu UID, FRU, XGMI, temp-metric, and RAS subsystems from SMU-owned data.
- Risks: almost every feature is version/capability gated; temperature/system-metric outputs pack enum sensor IDs into the upper byte of 32-bit values, so consumers must match that ABI exactly; HBM/AID/XCD loops depend on hardware masks being sane; some “current” metrics intentionally report only the first instance.
- Study notes: read `setup_driver_pptable()` first, then `get_system_metrics_table()`, then the temp/XCP/GPU metrics exporters; the RAS EEPROM helper block at the end is a separate integration surface from normal telemetry.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.c`
- Purpose: APU-oriented SMU13.0.4 backend with its own PMFW message map, simplified table set, watermark programming, clock-limit handling, metrics export, and reset/performance-policy behavior.
- Important symbols/configuration: `smu_v13_0_4_message_map`, `smu_v13_0_4_feature_mask_map`, and `smu_v13_0_4_table_map` bind this PMFW ABI; `smu_v13_0_4_init_smc_tables()` only allocates watermarks/DPM clocks/metrics tables; `smu_v13_0_4_get_gpu_metrics()` emits `gpu_metrics_v2_1`; `smu_v13_0_4_set_soft_freq_limited_range()` uses dedicated per-domain messages instead of the generic indexed-clock SMU13 flow; `SMU_13_0_4_UMD_PSTATE_*` are hardcoded profile clock anchors.
- Dependencies: built on `smu_v13_0.c` common helpers plus 13.0.4 PMFW schema headers and `smu_cmn` table/message utilities. It marks `smu->is_apu = true`, which is a meaningful integration distinction.
- Integration role: provides the APU-specific `ppt_funcs` for clock policy, watermarks, sensor reads, and reset handling; for exact IP `13.0.4` it also uses a special mailbox base index via `smu_v13_0_4_init_msg_ctl()`.
- Risks: DPM handling is narrower than discrete backends; GFX uses fine-grained min/max limits while other clocks come from table indices; several outputs use hardcoded intermediate UMD state values; `force_clk_levels()` only supports a subset of clocks; disable path in `system_features_control()` carries an S4-specific reset workaround that is easy to regress.
- Study notes: read `ppt_funcs` first, then `init_smc_tables`, metrics readers, watermark programming, `get_dpm_ultimate_freq`/`set_soft_freq_limited_range`, and `set_performance_level`; note the reversed indexing for `FCLK`/`MCLK` DPM tables.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.h`
- Purpose: declaration header for the SMU13.0.4 PPT backend.
- Important symbols: `smu_v13_0_4_set_ppt_funcs(struct smu_context *smu)`.
- Dependencies: expects the shared SMU type definitions to provide `struct smu_context`.
- Integration role: lets probe/dispatch code select the APU backend at runtime.
- Risks/study notes: header is intentionally thin; all substantive policy is in the paired `.c` implementation.
