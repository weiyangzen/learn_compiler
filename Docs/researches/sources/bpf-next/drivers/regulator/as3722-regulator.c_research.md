# Research: sources/bpf-next/drivers/regulator/as3722-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/as3722-regulator.c`
- Large regulator driver for the AMS AS3722 PMIC. It dynamically builds `regulator_desc`s for 18 rails, using a lookup table plus DT-provided per-rail options such as external control and LDO3 tracking.
- Key structures are `as3722_reg_lookup[]`, `struct as3722_regulator_config_data`, and `struct as3722_regulators`. Special-case ops exist for LDO0, LDO3, LDO6, SD0/1/6, and SD2-5, with ext-control variants that omit direct enable/disable hooks.
- Dependencies: AS3722 MFD helpers (`as3722_read()`, `as3722_update_bits()`), regulator core regmap helpers, DT parsing via `of_regulator_match()`, and PMIC-specific fuse/control register definitions.
- Integration role: probe parses the parent `regulators` node, builds each descriptor, applies special initialization such as SD0 low-voltage fuse detection, LDO3 tracking mode, and current-limit tables, then registers each rail. If `ams,ext-control` is set, the driver first enables the regulator in hardware and then configures the PMIC’s external-enable routing.
- Risks/quirks: behavior varies substantially per regulator ID, so descriptor construction is easy to misread; `pdev->dev.of_node` is reassigned to the parent regulators node during DT parsing; externally controlled regulators are proactively enabled before their ext-control route is configured.
- Study notes: this is the most dynamically assembled file in the set; understanding it starts with `as3722_reg_lookup[]`, not the probe loop.
