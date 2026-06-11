# Research: sources/bpf-next/drivers/power/supply/max17040_battery.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/max17040_battery.c`
- Purpose: fuel-gauge driver for the MAX17040 family, supporting multiple chip-specific VCELL scalings, optional low-SOC/SOC-change interrupts, optional temperature IIO input, and DT-tunable alert/RCOMP behavior.
- Important symbols/config: `max17040_family[]` captures per-chip reset values, VCELL conversion, alert support, and RCOMP width; DT properties include `maxim,double-soc`, `maxim,alert-low-soc-level`, and `maxim,rcomp`; when SOC-change IRQs are unavailable the driver falls back to periodic polling work.
- Dependencies/integration: I2C regmap with 16-bit big-endian registers, optional IIO `"temp"` channel, supplier linkage for `POWER_SUPPLY_PROP_STATUS` via `power_supply_get_property_from_supplier()`, and chip selection through I2C/OF match tables.
- Risks/study notes: several low-level getters ignore `regmap_read()` return values and still return computed data; the alert threshold encoding is inverted (`32 - level`); `quirk_double_soc` changes both SOC extraction and alert-threshold bounds, so it is central to board bring-up.
