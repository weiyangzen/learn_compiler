# Research: sources/bpf-next/drivers/regulator/da9052-regulator.c

Source group: `group-003123-1d14a97e9015`
Grouped report: `Docs/researches/groups/group-003123-1d14a97e9015_research.md`

## `sources/bpf-next/drivers/regulator/da9052-regulator.c`
- Purpose: regulator driver for Dialog DA9052 and DA9053 PMICs, covering four buck converters and ten LDOs with chip-specific voltage/current characteristics.
- Important symbols/configuration: `struct da9052_regulator_info` stores a `regulator_desc` plus voltage range metadata and an optional DVC activate bit; `struct da9052_regulator` binds that metadata to a live PMIC instance. Two descriptor tables (`da9052_regulator_info[]`, `da9053_regulator_info[]`) differ mainly in BUCK4 characteristics and current-limit interpretation.
- Dependencies: depends on DA9052 MFD core/regmap helpers (`da9052_reg_read`, `da9052_reg_update`), mfd cell IDs from `mfd_get_cell(pdev)`, optional board platform data (`struct da9052_pdata`), and regulator regmap helpers for enable/is_enabled/get_voltage_sel.
- Integration role: probe determines the regulator ID from the child MFD cell, chooses the descriptor matching the PMIC chip revision, fills `regulator_config` with the shared regmap and optional init data, and registers the rail through the core.
- Behavioral details: buck current limits are packed two per register and decoded with odd/even masks; the selected current-limit table depends on chip type and whether the rail is BUCK1. Voltage mapping is mostly linear, except DA9052 BUCK4 above 3.0V where the selector step changes from 50mV to 100mV. Some rails are DVC-controlled and require asserting an activate bit after changing the selector.
- Risks: selector math is chip- and rail-specific, especially BUCK4’s split slope and DVC activation. `da9052_regulator_set_voltage_time_sel()` only returns nonzero timing for DVC rails; everything else appears instantaneous to the core. Misidentifying chip revision or MFD cell ID would yield incorrect voltage/current tables.
- Study notes: focus on `find_regulator_info()`, `da9052_list_voltage()`, and `da9052_regulator_set_voltage_sel()` to understand the main hardware quirks. The macros define most of the register map compactly, so reading them alongside the static tables is essential.
