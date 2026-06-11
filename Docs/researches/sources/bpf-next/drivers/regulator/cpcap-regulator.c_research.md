# Research: sources/bpf-next/drivers/regulator/cpcap-regulator.c

Source group: `group-003123-1d14a97e9015`
Grouped report: `Docs/researches/groups/group-003123-1d14a97e9015_research.md`

## `sources/bpf-next/drivers/regulator/cpcap-regulator.c`
- Purpose: PMIC regulator driver for Motorola CPCAP variants. It exposes a table-driven set of regulators whose register layouts and voltage tables vary by SoC family (`omap4`, `mot`, `xoom`).
- Important symbols/configuration: `struct cpcap_regulator` extends `regulator_desc` with `assign_reg`/`assign_mask` for resource-assignment handling; `CPCAP_REG(...)` builds regulator descriptors; `cpcap_regulator_ops` uses regmap-backed voltage selector helpers plus custom enable/disable and mode hooks.
- Dependencies: relies on parent MFD regmap (`dev_get_regmap(pdev->dev.parent, NULL)`), DT match data from `cpcap_regulator_id_table`, regulator core registration via `devm_regulator_register()`, and Motorola CPCAP register definitions from `linux/mfd/motorola-cpcap.h`.
- Integration role: probe selects one SoC-specific regulator table from OF compatible data, then registers each non-`unknown_val_tbl` regulator with the core. `config.driver_data` passes the per-regulator table entry into runtime ops via `rdev_get_drvdata()`.
- Behavioral details: `cpcap_regulator_enable()` / `disable()` optionally toggle assignment registers when `enable_val` carries `CPCAP_REG_OFF_MODE_SEC`, implementing the secondary-resource “off mode” quirk. Mode control is effectively audio-style low-power vs normal through `CPCAP_BIT_AUDIO_LOW_PWR`.
- Risks: the driver is heavily data-table driven, so wrong masks or `enable_val` constants silently change hardware behavior. Some regulators intentionally share assignment bits or use odd tables (`vrf1_val_tbl`, `unknown_val_tbl`), and probe skips unknown-voltage regulators entirely. `cpcap_regulator_get_mode()` ignores `regmap_read()` errors and returns mode from an unchecked `value`.
- Study notes: compare the three SoC tables to see how the same logical rail changes register fields and enable values. `SW5` and `VAUDIO` show the most obvious special behavior. The driver mostly delegates policy to the core; the file’s complexity is in encoded register metadata.
