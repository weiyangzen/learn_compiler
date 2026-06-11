# Research: sources/bpf-next/drivers/power/supply/pf1550-charger.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/pf1550-charger.c`
- Purpose: NXP PF1550 charger wrapper that exposes separate charger and battery power-supply devices, configures charger registers, and reacts to PF1550 charger IRQs through delayed work.
- Important symbols: `struct pf1550_charger`, helpers like `pf1550_get_charger_state()`, `pf1550_get_battery_health()`, and register-programming helpers `pf1550_set_constant_volt()`, `pf1550_set_min_system_volt()`, `pf1550_set_thermal_regulation_temp()`.
- Configuration and dependencies: depends on parent PF1550 MFD data (`struct pf1550_ddata` and register macros from `<linux/mfd/pf1550.h>`), optional parent properties `nxp,min-system-microvolt` and `nxp,thermal-regulation-celsius`, and `power_supply_get_battery_info()`.
- Integration role: registers `pf1550-charger` and `pf1550-battery`, requests 5 IRQs, logs charger/battery/vbus state transitions in delayed work, and pushes `power_supply_changed()` on VBUS attach/detach.
- Property model: charger supply only advertises `ONLINE`, `MODEL_NAME`, `MANUFACTURER`; battery supply reuses the same getter to expose status/charge type/health/presence plus strings.
- Risks and study notes: `pf1550_reg_init()` comments say mode 2 should be enabled when using a battery, but the code enables it only when `power_supply_get_battery_info()` fails, which looks inverted; most of the driver is policy/config, not measurement-heavy.
