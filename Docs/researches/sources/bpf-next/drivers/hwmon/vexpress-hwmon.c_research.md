# Research: sources/bpf-next/drivers/hwmon/vexpress-hwmon.c

Source group: `group-001898-816045b4bf7e`
Grouped report: `Docs/researches/groups/group-001898-816045b4bf7e_research.md`

## `sources/bpf-next/drivers/hwmon/vexpress-hwmon.c`
- Purpose: thin hwmon wrapper for Versatile Express sensor config blocks, translating simple regmap-backed values into standard sysfs attributes.
- Important symbols: `struct vexpress_hwmon_type` binds an OF compatible string to a sensor name and attribute-group set; `vexpress_hwmon_u32_show()` and `vexpress_hwmon_u64_show()` read one or two config registers and divide by a per-attribute scale stored in `sensor_dev_attr.index`.
- Configuration/integration: `of_device_get_match_data()` selects one of the `volt`, `amp`, `temp`, `power`, or `energy` layouts; `devm_regmap_init_vexpress_config()` provides the backing register map; label visibility is conditional on a DT `label` property.
- Build/config notes: the `arm,vexpress-volt` node is compiled out when `CONFIG_REGULATOR_VEXPRESS` is enabled, avoiding overlap with the regulator driver.
- Risks/study notes: energy reads are split across two 32-bit registers with no visible latching, so a counter rollover between low/high reads could tear the reported 64-bit value.
