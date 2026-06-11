# Research: sources/bpf-next/drivers/regulator/renesas-usb-vbus-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/renesas-usb-vbus-regulator.c`
- Purpose: very small platform regulator driver exposing a fixed 5V USB VBUS output for Renesas RZ/G2L; enable state is controlled through the parent device’s regmap.
- Important symbols/configuration: `rzg2l_usb_vbus_reg_ops` uses generic regmap helpers; `rzg2l_usb_vbus_rdesc` defines a single `vbus` regulator with `fixed_uV = 5000000`, `enable_reg = 0`, `enable_mask = BIT(0)`, and `enable_is_inverted = true`.
- Dependencies/integration: `probe()` fetches the parent regmap via `dev_get_regmap(dev->parent, NULL)` and looks up a child DT node named `"regulator-vbus"` under the parent OF node; registration is via `devm_regulator_register()`.
- Risks/study notes: this driver assumes register offset 0 on the parent regmap is the enable bit, so binding to the wrong parent/register layout would be fatal; DT structure is strict because absence of the `"regulator-vbus"` child aborts probe.
