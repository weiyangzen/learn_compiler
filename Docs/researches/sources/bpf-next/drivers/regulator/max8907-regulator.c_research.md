# Research: sources/bpf-next/drivers/regulator/max8907-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max8907-regulator.c`
- Purpose: regulator child driver for MAX8907, covering SD rails, many LDOs, fixed rails, battery-backed outputs, and 5V/3.3V outputs with hardware-controlled fallbacks.
- Important symbols/config: descriptor macros (`REG_LDO`, `REG_OUT5V`, `REG_BBAT`, etc.) generate the rail table; DT parsing uses a static `max8907_matches[]`; probe duplicates descriptor array into writable storage to patch SD1 voltage range for revision-B silicon and to swap ops to `*_hwctl_ops` if hardware sequencing is not I2C-controlled.
- Dependencies/integration: platform driver under `max8907` MFD using `regmap_gen`; BBAT/SDBY/VRTC rails are dynamically pointed at the MBATT supply name discovered from init data.
- Risks/study notes: probe mutates `idata->supply_regulator` for some rails and assumes `idata` exists, so null init-data handling is fragile; hardware-control detection changes the available regulator ops after reading enable registers, which affects whether consumers can toggle rails.
