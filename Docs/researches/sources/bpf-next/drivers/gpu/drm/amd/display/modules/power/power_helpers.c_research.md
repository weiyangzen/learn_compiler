# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/power_helpers.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/power_helpers.c`
- Purpose: mixed power-management helper implementation covering ABM/DMCU IRAM programming, DMUB ABM config loading, PSR/PSR-SU calculations, Replay config helpers, and custom backlight profile export.
- Important symbols/config: static ABM tuning tables (`min_reduction_table*`, `abm_config`, `abm_settings*`), packed IRAM layouts `iram_table_v_2` / `iram_table_v_2_2`, loaders `dmcu_load_iram` / `dmub_init_abm_config`, PSR helpers `is_psr_su_specific_panel`, `mod_power_calc_psr_configs`, Replay helpers like `set_replay_frame_skip_number`.
- Dependencies: heavy coupling to DMCU/ABM/DC core types, DPCD caps, panel replay/PSR fields, endian conversion helpers, and ASSERT/macros from the display stack.
- Integration role: central utility layer for firmware-side backlight/power tuning and for deriving PSR/Replay parameters from timing and sink capabilities.
- Risks/study notes: this file is full of hardware/spec magic numbers and packed data tables; endianness handling differs by ABM version, and panel-specific whitelist/blacklist logic for PSR-SU is encoded inline by sink IDs.
