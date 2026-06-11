# Research: sources/bpf-next/drivers/regulator/rtq2134-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rtq2134-regulator.c`
- Purpose: three-buck Richtek regulator driver with DVS0/DVS1 banks, per-buck selectable suspend bank usage, mode control, ramp delay, and UV/OV/OT error reporting.
- Important symbols/configuration: `struct rtq2134_regulator_desc` extends `regulator_desc` with proprietary mode/suspend/DVS-control register locations; macro `RTQ2134_BUCK_DESC()` materializes three nearly identical descriptors. `rtq2134_buck_of_parse_cb()` programs per-regulator DT booleans `"richtek,use-vsel-dvs"` and `"richtek,uv-shutdown"` directly into hardware.
- Dependencies/integration: I2C regmap, regulator core, and DT per-regulator parsing via each descriptor’s `of_parse_cb`.
- Risks: the driver mutates hardware during DT parse, before registration, which means property errors can partly program the chip. Error reporting pulls from latched fault-record registers, so semantics are historical rather than necessarily live state.
- Study notes: this file is a good example of extending `regulator_desc` with driver-private register metadata and then downcasting `rdev->desc` in ops.
