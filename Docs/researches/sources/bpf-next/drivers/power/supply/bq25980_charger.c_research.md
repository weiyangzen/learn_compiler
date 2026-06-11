# Research: sources/bpf-next/drivers/power/supply/bq25980_charger.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/bq25980_charger.c`
- Purpose: charger driver for `BQ25980/BQ25975/BQ25960` charge-pump devices, exporting one charger power-supply and one battery-view power-supply.
- Important symbols/config: `struct bq25980_chip_info` holds per-variant limit tables and `regmap_config`; `struct bq25980_state` tracks protection/online/bypass/ADC state; helper setters/getters translate BUS OCP/OVP and BAT OCP/OVP between raw register codes and power-supply properties.
- Configuration surface: DT properties `ti,watchdog-timeout-ms`, `ti,sc-ovp-limit-microvolt`, `ti,sc-ocp-limit-microamp`, `ti,bypass-ovp-limit-microvolt`, `ti,bypass-ocp-limit-microamp`, and `ti,bypass-enable`; battery limits also come from `power_supply_get_battery_info()`.
- Dependencies/integration: `regmap`, the local header constants, Linux power-supply core, optional IRQ, and I2C ID-based variant selection.
- Risks/study notes: setters mutate shared state such as `state.bypass`/`state.ce` without locking while IRQ/get paths also use that state; `bq25980_set_input_curr_lim()` clamps to `busocp_sc_max` when `state.bypass` is true and to `busocp_byp_max` otherwise, which looks naming-inverted; `bq25980_power_supply_init()` collapses registration failures to `-EINVAL`, hiding real causes; the driver maps writable `STATUS` to charge-enable and `CHARGE_TYPE` to bypass mode, so the ABI is policy-oriented rather than purely descriptive.
