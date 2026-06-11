# Research: sources/bpf-next/drivers/regulator/vexpress-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/vexpress-regulator.c`
- Purpose: Versatile Express regulator wrapper that reads/writes a single regmap value representing voltage in microvolts.
- Key symbols/config: `vexpress_regulator_get_voltage()` and `_set_voltage()` access regmap register `0`; probe allocates a runtime `regulator_desc`, marks it `continuous_voltage_range`, and chooses read-only vs read-write ops depending on whether DT constraints provide both `min_uV` and `max_uV`.
- Integration, risks, study notes: depends on `devm_regmap_init_vexpress_config()` and DT regulator init data; there is no explicit enable path, only voltage get/set; `set_voltage()` ignores `max_uV` and `selector`, so correctness relies on regulator-core constraint checks rather than driver-side validation.
