# Research: sources/bpf-next/drivers/regulator/rohm-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rohm-regulator.c`
- Purpose: shared helper module, not a standalone regulator driver, providing common ROHM PMIC support for DT-programmed DVS levels and restricted voltage changes.
- Important symbols/configuration: `set_dvs_level()` reads properties like `"rohm,dvs-run-voltage"` / `"idle"` / `"suspend"` / `"lpsr"` / `"snvs"` and maps them to selector writes; `rohm_regulator_set_dvs_levels()` iterates over `struct rohm_dvs_config` bitmaps; `rohm_regulator_set_voltage_sel_restricted()` rejects voltage changes while enabled.
- Dependencies/integration: exported symbols are meant for other ROHM regulator drivers; logic depends on `struct regulator_desc` voltage listing helpers and regmap.
- Risks/study notes: `set_dvs_level()` explicitly does not support pickable linear ranges (`linear_range_selectors_bitfield`), and it linearly scans all selectors looking for an exact uV match. Drivers reusing this helper must ensure descriptor voltage representation is compatible.
