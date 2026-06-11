# Research: sources/bpf-next/drivers/regulator/rt5759-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt5759-regulator.c`
- Purpose: single buck regulator driver for RT5759/RT5759A with voltage, mode, ramp, discharge, and programmable OCP/OTP thresholds.
- Important symbols/configuration: `struct rt5759_priv` stores chip type, which changes only the voltage step (`10mV` vs `12.5mV`) and whether watchdog support exists. `rt5759_set_ocp()` and `rt5759_set_otp()` translate requested protection thresholds into compact register fields with protection-only severity handling.
- Dependencies/integration: DT compatible selects chip type; optional device property `"richtek,watchdog-enable"` applies only to RT5759A; manufacturer register must equal `0x82`.
- Risks: `rt5759_set_mode()` writes `RT5759_REG_STATUS` while `get_mode()` reads `RT5759_REG_DCDCCTRL`; if that reflects real hardware split control/status it is fine, but it is a point worth validating. Register accessibility is gated by `chip_type` via `rt5759_is_accessible_reg()`.
- Study notes: descriptor is assembled in `rt5759_regulator_register()` rather than statically, so chip-type differences are localized there.
