# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.c

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.c`
- Purpose: newer ATOM firmware control layer for newer table formats; it parses v4 voltage/AVFS data and SMU-related firmware tables, and executes firmware command tables for SoC15-style clock queries.
- Important symbols: voltage parsing is split between `pp_atomfwctrl_lookup_voltage_type_v4()`, `pp_atomfwctrl_is_voltage_controlled_by_gpio_v4()`, and `pp_atomfwctrl_get_voltage_table_v4()`; clock helpers include `pp_atomfwctrl_get_gpu_pll_dividers_vega10()` and `pp_atomfwctrl_get_clk_information_by_clkid()`; firmware table decoders populate boot values, AVFS parameters, GPIO info, and SMC DPM parameters.
- Dependencies/integration: depends on `atomfirmware.h`, ATOM master-table index macros, `smu_atom_get_data_table()`, `amdgpu_atom_execute_table()`, and `pp_hwmgr->adev`; this is the firmware-table counterpart to the older `ppatomctrl.c`.
- Risks/study notes: only specific table revisions are accepted (`firmwareinfo` 3.1/3.2, profiling 4.1/4.2), so unsupported revisions hard-fail; the v4.2 AVFS branch mixes `profile` and `profile_v4_2` access, which is easy to get wrong and deserves scrutiny; voltage table population changes behavior by `voltage_mode`, so callers must know whether they want GPIO LUT or SVID2 metadata.
