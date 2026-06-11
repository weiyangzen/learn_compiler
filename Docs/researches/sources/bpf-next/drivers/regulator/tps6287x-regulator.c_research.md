# Research: sources/bpf-next/drivers/regulator/tps6287x-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/tps6287x-regulator.c`
Purpose: TPS6287x regulator driver with pickable linear ranges, selectable ramp table, and optional constraint-guided range locking. Important pieces are the four `linear_range`s, `tps6287x_best_range()`, custom `tps6287x_map_voltage()`, and `reg_data->range` chosen from `init_data->constraints.apply_uV`; mode control uses `TPS6287X_CTRL1_FPWMEN`. Dependencies/integration: i2c/regmap/regulator core pickable-range helpers, OF regulator init data. Risks/study notes: `reg_data` is attached to `rdev->reg_data` after registration, so map logic depends on post-register state; if constraints do not request a fixed range, the generic pickable mapper is used instead.
