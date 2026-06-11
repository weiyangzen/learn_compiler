# Research: sources/bpf-next/drivers/regulator/max77857-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77857-regulator.c`
- Purpose: shared single-regulator driver for MAX77831/MAX77857/MAX77859/MAX77859A buck-boost converters, with variant-specific voltage encoding, mode control, status/error reporting, and optional current-limit support on 59A.
- Important symbols/config: `enum max77857_id` drives runtime descriptor mutation; MAX77859 uses 10-bit voltage selectors written via `regmap_bulk_write()` plus `MAX77859_CONT3_DVS_START`; resistor-divider DT properties `adi,rtop-ohms`/`adi,rbot-ohms` rewrite the exposed linear range at probe time.
- Dependencies/integration: I2C/regmap driver using one mutable global `max77857_regulator_desc`; reads optional `adi,switch-frequency-hz` and adjusts ramp table selection for MAX77831/MAX77857.
- Risks/study notes: descriptor and linear-range arrays are global mutable state, so multiple device instances or mixed variants in one system could interfere with each other; `dev_set_drvdata(dev, (void *)id)` stores an enum as a pointer for `volatile_reg`, which is intentional but brittle.
