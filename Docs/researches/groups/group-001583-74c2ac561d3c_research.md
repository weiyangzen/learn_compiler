## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.h`
- Purpose: Southern Islands legacy DPM definition hub. It collects register IDs, default tuning constants, limits, enums, and the driver-side state structs used to build SMC tables and track runtime PM state.
- Important symbols/configuration: large blocks of `SI_*`/`SISLANDS_*` defaults encode power, thermal, clock, PCIe, ULV, CAC, and DTE tuning. `enum si_pcie_gen`, `struct rv7xx_pl`, `struct si_ps`, and the layered `rv7xx_power_info -> evergreen_power_info -> ni_power_info -> si_power_info` hierarchy are central.
- Dependencies: includes `amdgpu_atombios.h` for AtomBIOS voltage/state tables and `sislands_smc.h` for packed SMC-facing layouts and array sizes.
- Integration role: `struct si_power_info` is the top-level per-device container tying together clock register snapshots, MC register tables, leakage/voltage data, SMC SRAM offsets, powertune/DTE configuration, and scratch copies of firmware tables.
- Risks: many structs rely on positional embedding comments like “must be first!”, so layout changes would break code that upcasts or assumes common prefixes. Hardcoded defaults and magic register values are ASIC-specific and fragile. The `SI_TEMP_RANGE_*` comment suggests uncertainty in thermal bounds.
- Study notes: read this together with `sislands_smc.h` to separate host-side policy/state from packed firmware ABI. The MC/CAC/DTE substructures show what firmware tables the driver must populate before messaging the SMC.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_smc.c`
- Purpose: low-level SMC SRAM/register access helpers for SI-era firmware loading and messaging.
- Important symbols/configuration: `si_set_smc_sram_address()` validates alignment/bounds; `amdgpu_si_copy_bytes_to_smc()` writes BE-formatted SRAM contents with a final RMW path for trailing bytes; `amdgpu_si_send_msg_to_smc()` uses per-message timeouts; `amdgpu_si_load_smc_ucode()` streams aligned firmware into SMC SRAM with auto-increment enabled.
- Dependencies: uses `amdgpu_device`, firmware headers from `amdgpu_ucode.h`, message/result enums from `ppsmc.h`, and SI/SMU register macros from generated `*_d.h` and `*_sh_mask.h` headers.
- Integration role: this is the bridge between firmware blobs in `adev->pm.fw`, kernel PM code, and the SMC microcontroller. Higher-level DPM code depends on these helpers to boot the SMC, send control messages, and poke table entries.
- Risks: address/size validation is strict and alignment-sensitive. The code assumes SMC address space is big-endian and firmware size is 4-byte aligned. `amdgpu_si_program_jump_on_start()` passes `sizeof(data)+1` as the limit, which is intentionally tiny and worth double-checking when reasoning about safety.
- Study notes: the locking discipline is important: SRAM indirect access is serialized with `adev->reg.smc.lock`. Timeout behavior in `send_msg` is a good place to study firmware latency expectations.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/sislands_smc.h`
- Purpose: packed ABI definition for SI/Sea Islands SMC firmware tables, status blocks, and soft-register offsets.
- Important symbols/configuration: `#pragma pack(push, 1)` makes layout exact. Key packed types include `SISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `SISLANDS_SMC_STATETABLE`, `PP_SIslands_CacConfig`, `SMC_SIslands_MCRegisters`, `SMC_SISLANDS_SPLL_DIV_TABLE`, and `Smc_SIslands_DTE_Configuration`. Soft-register offsets such as `SI_SMC_SOFT_REGISTER_*` define the SRAM mailbox layout.
- Dependencies: includes `ppsmc.h` and declares exported SI SMC helper prototypes implemented in `si_smc.c`.
- Integration role: driver code fills these exact binary structures and copies them into SMC SRAM; the firmware interprets them directly, so this header is effectively an on-device ABI contract.
- Risks: any field reorder, packing change, or type-width mismatch would corrupt firmware communication. Flexible array/member layout in `SISLANDS_SMC_SWSTATE` and the embedded `driverState` plus `dpmLevels[]` table need careful size reasoning.
- Study notes: compare this with `si_dpm.h`: this file is firmware-facing, while `si_dpm.h` is richer host-side metadata. The firmware header offset macros near the end show how the driver locates tables inside SMC firmware images.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/Makefile`
- Purpose: kbuild fragment assembling the PowerPlay subsystem.
- Important symbols/configuration: `PP_LIBS = smumgr hwmgr`, recursive inclusion via `$(addsuffix /Makefile, ...)`, and `POWER_MGR-y = amd_powerplay.o`.
- Dependencies: depends on `FULL_AMD_PATH`/`AMD_PP_PATH` and subordinate `smumgr`/`hwmgr` Makefiles to extend `AMD_POWERPLAY_FILES`.
- Integration role: this is the aggregation point that pulls in the PowerPlay core plus its sub-libraries for AMDGPU builds.
- Risks: build composition is string/list based; incorrect path variables or missing subordinate Makefiles would silently change the object list.
- Study notes: useful mostly for understanding compilation boundaries: `amd_powerplay.o` is the front door, while most hardware-specific behavior lives under `hwmgr` and `smumgr`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/amd_powerplay.c`
- Purpose: top-level AMDGPU PowerPlay adapter exposing `amd_pm_funcs` and the IP block lifecycle around `pp_hwmgr`.
- Important symbols/configuration: `amd_powerplay_create/destroy`, `pp_ip_funcs`, `pp_smu_ip_block`, and the large `pp_dpm_funcs` vtable. Thermal shutdown handling lives in `pp_swctf_delayed_work_handler()`. Runtime control flows through wrappers like `pp_dpm_force_performance_level()`, fan/sensor methods, BACO hooks, power profile switching, and clock queries.
- Dependencies: consumes `pp_hwmgr`, `hwmgr_*` lifecycle helpers, `phm_*` helper layer, `amdgpu_bo_*`, firmware release helpers, and many callback tables under `hwmgr->hwmgr_func`/`smumgr_funcs`.
- Integration role: this file is the compatibility/service layer between core AMDGPU PM interfaces and backend ASIC-specific managers. It owns the IP block registration and forwards almost every policy operation into `hwmgr`.
- Risks: many APIs degrade to `0` or `-EOPNOTSUPP` when callbacks are absent, so behavior varies widely by ASIC/backend. `pp_dpm_set_pp_table()` copies `size` bytes into a duplicated table without visible bounds checking against `soft_pp_table_size`; correctness depends on caller discipline. Several paths require `AMD_DPM_FORCED_LEVEL_MANUAL`, so user-visible controls are mode-sensitive.
- Study notes: use this as the call-routing map. The `pp_dpm_funcs` table shows the externally reachable surface area, while `pp_ip_funcs` shows init/suspend/resume sequencing.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/Makefile`
- Purpose: kbuild list for the hardware-manager portion of PowerPlay.
- Important symbols/configuration: `HARDWARE_MGR` enumerates generic plumbing plus ASIC-specific backends (`smu7_hwmgr`, `vega10_hwmgr`, BACO helpers, PPT table processors, thermal/powertune code).
- Dependencies: appended into `AMD_POWERPLAY_FILES` through `AMD_PP_PATH`.
- Integration role: defines which hardware-manager source files participate in the PowerPlay build and shows supported ASIC generations in this subset.
- Risks: the list is the effective feature matrix; removing an object drops support silently at link/build level.
- Study notes: helpful for navigating scope. The presence of multiple `*_baco.c` files and generic helpers mirrors the separation between shared sequencing logic and ASIC-specific register tables.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.c`
- Purpose: CI-family BACO entry/exit implementation using hardcoded register command tables.
- Important symbols/configuration: static `baco_cmd_entry` arrays describe GPIO masking, FB request rejection, BCLK switching, PLL shutdown, and enter/exit sequences. `ci_baco_set_state()` selects the sequence based on `enum BACO_STATE`.
- Dependencies: relies on `common_baco` execution helpers, `smu7_baco_get_state()`, `pp_hwmgr`, and many generated register/mask headers for GMC/BIF/DCE/SMU/GFX blocks.
- Integration role: backend hook for CI-class hardware when PowerPlay asks to change BACO state.
- Risks: these sequences are pure magic-number hardware scripts; register order and wait conditions are critical. Error handling is coarse: any failed sub-sequence collapses to `-EINVAL`.
- Study notes: compare with `fiji_baco.c` and `polaris_baco.c` to see how BACO support is largely table-driven, with per-ASIC differences isolated to the command arrays.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.h`
- Purpose: minimal declaration header for CI BACO support.
- Important symbols/configuration: includes `smu7_baco.h` and exports `ci_baco_set_state(struct pp_hwmgr *, enum BACO_STATE)`.
- Dependencies: depends on the SMU7 BACO state enum/types.
- Integration role: lets the relevant SMU7/hwmgr backend call the CI BACO implementation.
- Risks: none in the header itself beyond standard prototype drift risk.
- Study notes: thin wrapper; the real content is entirely in `ci_baco.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.c`
- Purpose: shared interpreter for BACO command tables.
- Important symbols/configuration: `baco_wait_register()` polls a masked register value with a 5-second max (`5000 * msleep(1)`), `baco_cmd_handler()` executes `CMD_WRITE`, `CMD_READMODIFYWRITE`, `CMD_WAITFOR`, and delay commands, and `baco_program_registers()` / `soc15_baco_program_registers()` walk command arrays.
- Dependencies: uses `pp_hwmgr`, `amdgpu_device`, and MMIO helpers `RREG32/WREG32`; the SOC15 variant also uses `adev->reg_offset[...]` indirection.
- Integration role: central reusable engine behind all table-based BACO implementations in this subset.
- Risks: `CMD_READMODIFYWRITE` applies `(data & ~mask) | (value << shift)` without re-masking the shifted value, so callers must ensure `value` fits the field. Polling sleeps in 1 ms units, which is simple but coarse for tight hardware timing.
- Study notes: understanding this file makes the per-ASIC BACO files much easier to read; they are data, this file is the executor.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.h`
- Purpose: shared BACO command definitions and executor prototypes.
- Important symbols/configuration: `enum baco_cmd_type`, `struct baco_cmd_entry`, `struct soc15_baco_cmd_entry`, plus prototypes for `baco_program_registers()` and `soc15_baco_program_registers()`.
- Dependencies: includes `hwmgr.h` for `pp_hwmgr`.
- Integration role: this header defines the mini-DSL used by all BACO table files.
- Risks: include guard is misspelled as `__COMMON_BOCO_H__`; it still works locally but is an obvious typo to keep in mind during search/refactor work.
- Study notes: the command struct fields map directly onto `common_baco.c`’s interpreter logic; `timeout` is reused as a delay duration for delay commands.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.c`
- Purpose: Fiji-specific BACO sequence definitions and state switch entrypoint.
- Important symbols/configuration: same pattern as CI, but with Fiji-specific `clk_req_b_tbl`, different PLL/power sequencing, and a more extensive `clean_baco_tbl` wiping BIOS scratch registers `0..15`.
- Dependencies: same shared BACO engine and SMU7 state helpers, but with Fiji-era register header sets.
- Integration role: PowerPlay backend hook for Fiji BACO transitions.
- Risks: as with other BACO files, success depends on exact register scripts and wait conditions. The broader scratch-register cleanup implies stronger assumptions about firmware/boot state restoration.
- Study notes: compare `enter_baco_tbl` and `exit_baco_tbl` against CI to see how ASIC revisions changed required clock and isolation sequencing.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.h`
- Purpose: declaration header for Fiji BACO support.
- Important symbols/configuration: includes `smu7_baco.h`; exports `fiji_baco_set_state()`.
- Dependencies: SMU7 BACO types and `pp_hwmgr`.
- Integration role: enables backend wiring from SMU7/hwmgr code into Fiji-specific BACO logic.
- Risks: minimal; standard prototype-only header.
- Study notes: another thin facade around the implementation file.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hardwaremanager.c`
- Purpose: generic helper layer (`phm_*`) that wraps `hwmgr_func` callbacks and centralizes common policy glue.
- Important symbols/configuration: `PHM_FUNC_CHECK` enforces `hwmgr`/callback-table presence. Key flows include `phm_setup_asic`, `phm_enable_dynamic_state_management`, `phm_start_thermal_controller`, display config storage, clock queries, and thermal/controller teardown.
- Dependencies: depends heavily on `struct pp_hwmgr`, its `hwmgr_func` vtable, `smum_is_dpm_running()`, `amdgpu_passthrough()`, and platform capability flags such as `PHM_PlatformCaps_ThermalController`.
- Integration role: this is the common call layer used by `hwmgr.c` and `amd_powerplay.c` to access backend-specific methods with consistent guards and some shared state updates into `adev->pm.dpm.thermal`.
- Risks: behavior is inconsistent across helpers: some return `-EINVAL` when a callback is absent, others silently return `0`. `phm_store_dal_configuration_data()` returns `-EINVAL` if `store_cc6_data` is missing even after applying other display-related updates.
- Study notes: good file for understanding which operations are mandatory vs optional in the backend vtable. Thermal range propagation into `adev` happens here, not in ASIC-specific code.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr.c`
- Purpose: main hardware-manager lifecycle and ASIC dispatch logic.
- Important symbols/configuration: `hwmgr_early_init()` selects `smumgr_funcs`, initializes backend function pointers, adjusts feature masks/capabilities per family/chip, and handles quirks like disabling MCLK DPM on specific Bonaire variants. `hwmgr_hw_init/hw_fini/suspend/resume` orchestrate PPT init, backend init, power-state table setup, ASIC bring-up, DPM enablement, and thermal control. `hwmgr_handle_task()` routes high-level tasks like display changes and user state requests.
- Dependencies: external SMU function tables (`ci_smu_funcs`, `vega10_smu_funcs`, etc.), backend init helpers (`smu7_init_function_pointers`, `vega10_hwmgr_init`, `smu10_init_function_pointers`), `psm_*` power-state helpers, and `phm_*` wrapper APIs.
- Integration role: this is the core ASIC selection and lifecycle coordinator underneath `amd_powerplay.c`.
- Risks: capability/feature behavior is heavily table-free and encoded in `switch` statements, so adding ASICs or auditing support requires careful control-flow tracing. Several features are explicitly masked off for families/chips; user-visible PM behavior depends on these early decisions.
- Study notes: this is the best file to understand supported generations and why each one gets different SMU/hwmgr plumbing. The `workload_prority` field is misspelled throughout, so search accordingly.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr_ppt.h`
- Purpose: PowerPlay table record definitions for clock/voltage, multimedia clocks, PCIe, and GPIO metadata.
- Important symbols/configuration: variable-length table structs such as `phm_ppt_v1_clock_voltage_dependency_table`, `phm_ppt_v1_mm_clock_voltage_dependency_table`, `phm_ppt_v1_voltage_lookup_table`, and `phm_ppt_v1_pcie_table`. Individual record types carry voltages, offsets, phases, CKS flags, and PCIe link parameters.
- Dependencies: includes `hardwaremanager.h`, `smumgr.h`, and `atom-types.h`.
- Integration role: backend PPT parsing code can use these definitions to materialize BIOS/firmware power tables into typed host-side data.
- Risks: flexible-array layouts require correct allocation sizing and count validation by callers. Several records mix indexed and absolute voltage fields, so parser logic must keep interpretation consistent.
- Study notes: this header is data-model oriented rather than executable logic. Pair it with PPT parser sources to see how AtomBIOS tables are translated into these runtime forms.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.c`
- Purpose: Polaris/VeGAM BACO implementation with variant-specific register scripts.
- Important symbols/configuration: standard BACO tables plus special `use_bclk_tbl_vg` and `turn_off_plls_tbl_vg` for `CHIP_VEGAM`. `polaris_baco_set_state()` branches on `hwmgr->chip_id` to choose the correct command tables before executing shared enter/exit logic.
- Dependencies: same shared BACO engine and SMU7 state helpers, but Polaris-era register header sets.
- Integration role: backend BACO transition handler for Polaris-class chips, including the VeGAM special case.
- Risks: the explicit chip-ID split shows that even closely related ASICs need different hardware scripts; applying the wrong sequence would be hazardous. Cleanup only clears BIOS scratch registers 6 and 7 here, unlike Fiji’s broader reset.
- Study notes: this file is the clearest example of data-driven ASIC divergence inside a shared implementation pattern.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/polaris_baco.h`
- Purpose: declaration header for Polaris BACO support.
- Important symbols/configuration: includes `smu7_baco.h`; exports `polaris_baco_set_state()`.
- Dependencies: SMU7 BACO enum/types and `pp_hwmgr`.
- Integration role: enables backend code to call Polaris-specific BACO state transitions.
- Risks: none beyond normal prototype/header drift concerns.
- Study notes: implementation details are entirely in `polaris_baco.c`.
