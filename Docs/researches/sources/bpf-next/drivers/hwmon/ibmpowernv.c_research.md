# Research: sources/bpf-next/drivers/hwmon/ibmpowernv.c

Source group: `group-001885-2bec64a69f0d`
Grouped report: `Docs/researches/groups/group-001885-2bec64a69f0d_research.md`

## `sources/bpf-next/drivers/hwmon/ibmpowernv.c`
- Purpose: PowerNV platform hwmon driver that synthesizes hwmon attributes from OPAL firmware sensor nodes in the device tree, covering fans, temps, voltages, currents, power, and energy.
- Important symbols/config: sensor taxonomy comes from `enum sensors`, `legacy_compatibles[]`, and `sensor_groups[]`; `show_sensor()` reads via `opal_get_sensor_data_u64()` and rescales temp/power; group enablement is modeled by `struct sensor_group_data` and per-group `enable` sysfs files.
- Dependencies/integration: heavily DT/firmware-driven; it walks `/ibm,opal/sensors` and optional `ibm,opal-sensor-group` nodes, translates OPAL naming into hwmon naming, then registers one hwmon device with dynamically built attribute groups.
- Risks/study notes: `sensor_groups[]` is global mutable state, with `attr_count`/`hwmon_index` updated during probe, so multi-device reentrancy is worth checking; newer DTs fall back to generic `"input"` naming when OPAL-style node names are absent; group lookup is an O(n²) DT walk and ties runtime availability to firmware grouping semantics.
