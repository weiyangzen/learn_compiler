# Research: sources/bpf-next/drivers/regulator/pv88080-regulator.h

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pv88080-regulator.h`
- Purpose: register and bit definitions for PV88080 AA/BA variants.
- Important symbols: separate AA/BA register addresses, common event/mask bits, buck enable/mode/current-limit masks, HVBUCK masks, and range-selection fields (`VDAC_RANGE`, `VRANGE_GAIN`).
- Dependencies/integration: consumed by `pv88080-regulator.c` to populate `pv88080_compatible_regmap` tables and decode voltage-range configuration.
- Risks: none visible beyond the usual need to keep AA/BA address tables aligned with datasheet revisions.
- Study notes: this header is key to understanding why the `.c` file can stay generic across silicon revisions.
