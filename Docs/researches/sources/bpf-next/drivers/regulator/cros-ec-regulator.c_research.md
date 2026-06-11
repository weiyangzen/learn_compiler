# Research: sources/bpf-next/drivers/regulator/cros-ec-regulator.c

Source group: `group-003123-1d14a97e9015`
Grouped report: `Docs/researches/groups/group-003123-1d14a97e9015_research.md`

## `sources/bpf-next/drivers/regulator/cros-ec-regulator.c`
- Purpose: regulator provider backed by ChromeOS Embedded Controller commands rather than direct MMIO/regmap. The EC owns enable state and voltage selection.
- Important symbols: `struct cros_ec_regulator_data` stores the dynamic `regulator_desc`, EC device pointer, regulator index, and the voltage table fetched from firmware. Ops are thin wrappers around `cros_ec_cmd()` for enable, disable, state query, get/set voltage, and list voltage.
- Dependencies: requires a parent `struct cros_ec_device` from platform data/driver data, EC command protocol structs from `linux/platform_data/cros_ec_proto.h`, DT node properties (`reg` and regulator init data), and regulator core registration with `devm_regulator_register()`.
- Integration role: `cros_ec_regulator_probe()` parses the DT regulator node, queries firmware info with `EC_CMD_REGULATOR_GET_INFO`, builds a runtime descriptor from that response, and registers one regulator instance. `desc->supply_name = "vin"` expresses an upstream supply name to the core.
- Behavioral details: voltage selection is quantized to exact millivolts. `cros_ec_regulator_set_voltage()` rounds `min_uV` up and `max_uV` down to mV, rejecting ranges that collapse after conversion. `cros_ec_regulator_init_info()` clamps firmware-reported voltage count to the fixed response array size and duplicates both the table and returned name.
- Risks: all control depends on EC command success and protocol correctness; there is no caching or regmap fallback. The driver trusts firmware-supplied voltage ordering and semantics. If firmware exposes non-mV-exact ranges, callers can see `-EINVAL` even for narrow microvolt requests.
- Study notes: this is a good example of a regulator provider whose capabilities are discovered at runtime rather than baked into tables. The probe path and `*_init_info()` are the key pieces; the regulator ops are straightforward RPC shims.
