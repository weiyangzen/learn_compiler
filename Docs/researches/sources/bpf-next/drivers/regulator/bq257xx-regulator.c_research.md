# Research: sources/bpf-next/drivers/regulator/bq257xx-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bq257xx-regulator.c`
- Purpose: regulator-facing OTG/VBUS driver for the TI BQ257xx charger family subset exposed through the parent MFD, currently hardwired to BQ25703 register definitions.
- Important symbols/configuration: `struct bq257xx_reg_data` stores the registered regulator, optional OTG enable GPIO, and descriptor copy. `bq25703_vbus_get_cur_limit()` / `_set_cur_limit()` translate current-limit register fields using `BQ25703_OTG_CUR_MASK` and step constants. Enable/disable paths optionally assert `otg_en_gpio` before/after the normal regmap bit update. `bq25703_vbus_desc` defines a single `vbus` regulator with programmable OTG voltage/current and `BQ25703_CHARGE_OPTION_3` enable bit.
- Dependencies: parent `bq257xx` MFD/regmap, regulator core, DT child lookup for `regulators/vbus`, optional GPIO consumer API.
- Integration role: `bq257xx_regulator_probe()` inherits the parent OF node, allocates per-instance state, optionally parses an `enable` GPIO from the `vbus` DT subnode, gets the parent regmap, and registers one regulator.
- Risks: the file name suggests family scope, but all visible constants and behavior are BQ25703-specific. Current-limit programming rejects requests that fall between hardware steps by checking post-division rounding. GPIO parsing is manual and silently degrades to register-only control when `-ENOENT` is returned.
- Study notes: very small driver; the interesting part is the mixed control path where OTG enable may require both a GPIO and a register bit.
