# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.c

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.c`
- Purpose: legacy/classic ATOMBIOS control layer for powerplay; it parses BIOS data tables and executes ATOM command tables to derive memory timings, PLL dividers, voltage tables, spread-spectrum settings, efuse data, AVFS/leakage info, and related hardware parameters.
- Important symbols/configuration: notable groups are MC timing extraction (`atomctrl_initialize_mc_reg_table*`, `atomctrl_retrieve_ac_timing`), PLL queries (`atomctrl_get_*_pll_dividers_*`), voltage/GPIO helpers (`atomctrl_get_voltage_table_v3`, `atomctrl_is_voltage_controlled_by_gpio_v3`, `atomctrl_get_pp_assign_pin`, EVV helpers), BIOS clock/reference accessors, internal SS helpers, efuse readout, and AVFS/leakage/EDC table readers.
- Dependencies/integration: depends on ATOM/BIOS layout headers (`atom.h`, `atombios.h`), `smu_atom_get_data_table()`, `amdgpu_atom_execute_table()`, `pp_debug.h` assertions, and many `pp_hwmgr` fields including `adev`, `chip_id`, and dynamic dependency tables; header-defined structs are ABI mirrors of BIOS table formats.
- Risks/study notes: this file is highly revision-sensitive and packed-structure-heavy, with pervasive endian conversion and raw offset walking; error codes are inconsistent (`-1`, `-EINVAL`, `-ENOENT`); `atomctrl_get_svi2_info()` dereferences `voltage_object` without a NULL check after lookup; `get_edc_leakage_table()` appears to ignore its `offset` because it increments `table_address` but returns `temp`, which makes `atomctrl_get_edc_leakage_table()` suspect.
