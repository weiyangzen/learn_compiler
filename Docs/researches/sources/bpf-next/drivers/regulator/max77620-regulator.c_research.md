# Research: sources/bpf-next/drivers/regulator/max77620-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max77620-regulator.c`
- Purpose: large PMIC regulator driver for MAX77620/MAX20024/MAX77663, handling SD/LDO rails, FPS sequencing, power modes, suspend/resume reprogramming, slew-rate control, and variant-specific tables.
- Important symbols/config: `struct max77620_regulator_info` combines register layout and `regulator_desc`; `RAIL_SD`/`RAIL_LDO` macros generate per-rail descriptors; `max77620_of_parse_cb()` consumes multiple `maxim,*fps*`, `maxim,power-ok-control`, and `maxim,ramp-rate-setting` properties and immediately calls `max77620_init_pmic()`.
- Dependencies/integration: platform child under an MFD parent (`struct max77620_chip`), using shared regmap and variant-specific descriptor arrays; suspend/resume hooks rewrite FPS slots/sources and power-ok configuration; `device_set_of_node_from_dev()` intentionally reuses the parent OF node.
- Risks/study notes: parse callback has side effects during registration, so DT parsing and hardware programming are tightly coupled; many rails differ only by tables/macros, so off-by-one or wrong variant table selection would be hard to spot; remote-sense fields exist in metadata but are not acted on in visible code.
