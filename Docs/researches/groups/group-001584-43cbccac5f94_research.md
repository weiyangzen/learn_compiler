## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.c`
- Purpose: embeds a large sentinel-terminated `vega10_fuses_default[]` lookup table and exposes `pp_override_get_default_fuse_value()` to fetch a default fuse record by 64-bit key.
- Important symbols: `struct phm_fuses_default` fields are the returned payload (`VFT2_*`, `VFT1_*`, `VFT0_*`); the table ends with an all-zero record; success returns `0`, miss returns `-EINVAL`.
- Dependencies/integration: depends only on `pp_overdriver.h` and kernel errno definitions; this is a pure data/provider module, likely used by higher-level power/AVFS override code that already knows the fuse key.
- Risks/study notes: lookup is O(n) linear scan over a very large static table; `result` is assumed non-NULL; manual field-by-field copy duplicates struct layout knowledge instead of `*result = list[i]`; the sentinel convention is critical to safe traversal.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.h`
- Purpose: declares the fuse-default ABI used by the overdriver helper.
- Important symbols: `struct phm_fuses_default` is a fixed 10-field record keyed by `uint64_t key`; `pp_override_get_default_fuse_value()` is the sole exported function.
- Dependencies/integration: pulls in `<linux/types.h>` and `<linux/kernel.h>`; other hwmgr code can include this header without needing the backing table details.
- Risks/study notes: no helper comments explain units/meaning of `VFT*` coefficients; callers must provide storage for `result` and interpret the coefficients consistently.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.c`
- Purpose: implements the power-state manager lifecycle and state switching logic for `pp_hwmgr`: table init/free, boot/performance state selection, user label lookup, and dynamic adjustment.
- Important symbols: `psm_init_power_state_table()` allocates a variable-sized power-state array using `get_num_of_pp_table_entries`, `get_power_state_size`, and `get_pp_table_entry`; `psm_set_boot_states()`, `psm_set_performance_states()`, and `psm_set_user_performance_state()` choose states by classification/UI label; `psm_adjust_power_state_dynamic()` coordinates display updates, DPM forcing, and workload-based power-profile mode changes.
- Dependencies/integration: tightly coupled to `struct pp_hwmgr`, `hwmgr->hwmgr_func` callbacks, `struct pp_power_state`, and external `phm_*` helpers for rule application, equality checks, display notifications, and SMC programming; uses kernel allocators and `fls()`.
- Risks/study notes: pointer arithmetic walks variable-sized state records via `ps_size`, so size/callback mismatches are dangerous; absence of a Boot-classified entry leaves `boot_ps/current_ps/request_ps` semantics implicit; `power_state_management()` copies `hwmgr->request_ps` into `current_ps` even when `new_ps` was passed separately, which can desynchronize requested vs applied state; error paths free shared buffers aggressively and return generic `-EINVAL`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_psm.h`
- Purpose: exports the power-state manager API used by the rest of powerplay hwmgr.
- Important symbols: init/fini (`psm_init_power_state_table`, `psm_fini_power_state_table`), preset selectors (`psm_set_boot_states`, `psm_set_performance_states`), user label lookup, and dynamic adjustment entrypoint.
- Dependencies/integration: includes `hwmgr.h`, so the interface is intentionally centered on `struct pp_hwmgr`, `struct pp_power_state`, and `enum PP_StateUILabel`.
- Risks/study notes: the header is a thin façade only; nearly all semantics live in `pp_psm.c` and external `hwmgr` callbacks, so callers need to understand those contracts.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.c`
- Purpose: legacy/classic ATOMBIOS control layer for powerplay; it parses BIOS data tables and executes ATOM command tables to derive memory timings, PLL dividers, voltage tables, spread-spectrum settings, efuse data, AVFS/leakage info, and related hardware parameters.
- Important symbols/configuration: notable groups are MC timing extraction (`atomctrl_initialize_mc_reg_table*`, `atomctrl_retrieve_ac_timing`), PLL queries (`atomctrl_get_*_pll_dividers_*`), voltage/GPIO helpers (`atomctrl_get_voltage_table_v3`, `atomctrl_is_voltage_controlled_by_gpio_v3`, `atomctrl_get_pp_assign_pin`, EVV helpers), BIOS clock/reference accessors, internal SS helpers, efuse readout, and AVFS/leakage/EDC table readers.
- Dependencies/integration: depends on ATOM/BIOS layout headers (`atom.h`, `atombios.h`), `smu_atom_get_data_table()`, `amdgpu_atom_execute_table()`, `pp_debug.h` assertions, and many `pp_hwmgr` fields including `adev`, `chip_id`, and dynamic dependency tables; header-defined structs are ABI mirrors of BIOS table formats.
- Risks/study notes: this file is highly revision-sensitive and packed-structure-heavy, with pervasive endian conversion and raw offset walking; error codes are inconsistent (`-1`, `-EINVAL`, `-ENOENT`); `atomctrl_get_svi2_info()` dereferences `voltage_object` without a NULL check after lookup; `get_edc_leakage_table()` appears to ignore its `offset` because it increments `table_address` but returns `temp`, which makes `atomctrl_get_edc_leakage_table()` suspect.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.h`
- Purpose: defines the classic ATOM control data structures and function prototypes used across hwmgr implementations.
- Important symbols/configuration: clock-divider structs for multiple ASIC generations, memory-clock parameter structs, spread-spectrum mode enum, voltage table/layout structs, MC register/timing table structs, GPIO pin assignment, AVFS parameter carrier, and EDC leakage table carriers.
- Dependencies/integration: includes `hwmgr.h`; this header is the typed contract for the many BIOS query helpers in `ppatomctrl.c`.
- Risks/study notes: the header mixes multiple generations and naming styles in one namespace, so callers must choose the matching struct/function pair carefully; many structs directly encode firmware/BIOS ABI shape, so field sizes/order are compatibility-sensitive.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.c`
- Purpose: newer ATOM firmware control layer for newer table formats; it parses v4 voltage/AVFS data and SMU-related firmware tables, and executes firmware command tables for SoC15-style clock queries.
- Important symbols: voltage parsing is split between `pp_atomfwctrl_lookup_voltage_type_v4()`, `pp_atomfwctrl_is_voltage_controlled_by_gpio_v4()`, and `pp_atomfwctrl_get_voltage_table_v4()`; clock helpers include `pp_atomfwctrl_get_gpu_pll_dividers_vega10()` and `pp_atomfwctrl_get_clk_information_by_clkid()`; firmware table decoders populate boot values, AVFS parameters, GPIO info, and SMC DPM parameters.
- Dependencies/integration: depends on `atomfirmware.h`, ATOM master-table index macros, `smu_atom_get_data_table()`, `amdgpu_atom_execute_table()`, and `pp_hwmgr->adev`; this is the firmware-table counterpart to the older `ppatomctrl.c`.
- Risks/study notes: only specific table revisions are accepted (`firmwareinfo` 3.1/3.2, profiling 4.1/4.2), so unsupported revisions hard-fail; the v4.2 AVFS branch mixes `profile` and `profile_v4_2` access, which is easy to get wrong and deserves scrutiny; voltage table population changes behavior by `voltage_mode`, so callers must know whether they want GPIO LUT or SVID2 metadata.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.h`
- Purpose: declares the newer firmware-control API and the decoded data carriers it fills.
- Important symbols/configuration: master-table index macros, `pp_atomfwctrl_voltage_table`, `pp_atomfwctrl_clock_dividers_soc15`, `pp_atomfwctrl_avfs_parameters`, GPIO/boot/SMC-DPM parameter structs, and the exported query functions.
- Dependencies/integration: includes `hwmgr.h`; acts as the public interface for SoC15-era BIOS/firmware parsing code in `ppatomfwctrl.c`.
- Risks/study notes: several struct fields are direct copies of firmware table layout, not normalized driver-level abstractions; consumers need to know units and revision assumptions from the implementation, because the header itself provides little semantic guidance.
