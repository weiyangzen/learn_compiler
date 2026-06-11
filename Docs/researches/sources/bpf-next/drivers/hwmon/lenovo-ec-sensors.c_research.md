# Research: sources/bpf-next/drivers/hwmon/lenovo-ec-sensors.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/lenovo-ec-sensors.c`
- Purpose: Lenovo ThinkStation EC hwmon driver reading temperatures and fan RPMs through Microchip EMI I/O registers.
- Important symbols/config: `get_ec_reg(page, index)`, DMI-selected `enum systems`, per-model `*_temp_map`, `*_fan_map`, label arrays, and model-specific `lenovo_ec_hwmon_info_*` channel tables.
- Dependencies/integration: DMI gating, raw I/O region `0x0900..0x090c`, platform bundle creation, mutex-serialized EC access, and hwmon `with_info` using per-model label/map indirection.
- Risks: signature validation appears wrong because the four byte comparisons are chained with `&&`, so a partial mismatch would not fail; `lenovo_ec_chip_info.info` is a global mutable pointer rewritten in probe; region management is manual and released in several paths, increasing cleanup fragility.
- Study notes: the exposed channel numbers are logical hwmon channels, while actual EC offsets come from the per-system maps. Read helpers are simple: page 2 for temperatures with a `0x40` bias, page 4 for 16-bit fan current/max values.
