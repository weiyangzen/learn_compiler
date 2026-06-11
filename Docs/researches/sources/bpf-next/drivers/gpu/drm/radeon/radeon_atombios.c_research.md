# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_atombios.c

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_atombios.c`
- Purpose: main ATOMBIOS parser/executor for Radeon display, clocks, power, voltage, VRAM, and BIOS scratch-register coordination; it converts firmware tables and command tables into driver-native connector, PLL, spread-spectrum, TV/LVDS, PM, and voltage state data.
- Important symbols/config: `radeon_lookup_i2c_gpio*`, `radeon_get_atom_connector_info_from_object_table()`, `radeon_get_atom_connector_info_from_supported_devices_table()`, `radeon_atom_get_clock_info()`, `radeon_atombios_get_*_ss_info()`, `radeon_atombios_get_power_modes()`, `radeon_atom_get_clock_dividers()`, `radeon_atom_set_voltage()`, `radeon_atom_get_voltage_table()`, `radeon_atom_init_mc_reg_table()`, plus many versioned `union` overlays for ATOM tables (`firmware_info`, `igp_info`, `power_info`, `voltage_object_info`, `vram_info`).
- Dependencies/integration: heavily depends on `atom_parse_data_header()`, `atom_parse_cmd_header()`, `atom_execute_table()`, Radeon ASIC-family macros (`ASIC_IS_DCE*`, `CHIP_*`), DRM connector/EDID helpers, I2C creation/lookup, encoder/connector registration helpers, and register read/write macros for scratch state.
- Risks/study notes: this code is version-gated and table-layout-sensitive; many paths trust BIOS-provided offsets/sizes and then manually walk variable-length records, so off-by-size/table-version mistakes are high-risk. Board-specific quirks materially change connector typing, DDC routing, and HPD interpretation; connector/power bugs often trace back here rather than later display code.
