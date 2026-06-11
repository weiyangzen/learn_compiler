# Research: sources/bpf-next/drivers/regulator/da903x-regulator.c

Source group: `group-003123-1d14a97e9015`
Grouped report: `Docs/researches/groups/group-003123-1d14a97e9015_research.md`

## `sources/bpf-next/drivers/regulator/da903x-regulator.c`
- Purpose: regulator driver for Dialog/Marvell DA9030/DA9034/DA9035 PMIC families. It supports many rails through one shared metadata table plus chip-specific quirks.
- Important symbols/configuration: `struct da903x_regulator_info` pairs a `regulator_desc` with raw register layout fields (`vol_reg`, `vol_shift`, `vol_nbits`, `update_reg`, enable bits). The macro families `DA903x_LDO` and `DA903x_DVC` generate the static descriptor table. `find_regulator_info()` resolves a platform ID to a table entry.
- Dependencies: uses MFD register access helpers `da903x_read()`, `da903x_update()`, `da903x_set_bits()`, `da903x_clr_bits()` against the grandparent DA903x device. Registration is platform-ID based, with optional platform init data from `dev_get_platdata()`.
- Integration role: platform devices identify rails by `pdev->id`; probe looks up the matching descriptor, patches in any special ops, and registers the regulator with the core. The core then handles generic consumer APIs and constraints.
- Behavioral details: common ops are simple selector/enable accessors. Notable quirks are `da9030_set_ldo1_15_voltage_sel()` requiring unlock bits and double-write, `da9030_*ldo14*` handling a non-linear “insane” selector encoding, `da9034_set_dvc_voltage_sel()` needing an explicit update bit, and LDO12 using two linear ranges.
- Risks: the file mutates entries in a global static descriptor table during probe (`ri->desc.ops`, `n_voltages`, linear ranges), which is simple but makes behavior instance-sensitive and non-const. Many register encodings are chip-specific and compact; a wrong `pdev->id` or table field means the wrong PMIC register gets touched. `check_range()` only validates `min_uV`, not the full `[min,max]` span.
- Study notes: start with `da903x_regulator_info[]` to map logical IDs to PMIC registers, then inspect the three quirk ops. This driver is mostly legacy platform-data style; there is no DT matching logic visible here.
