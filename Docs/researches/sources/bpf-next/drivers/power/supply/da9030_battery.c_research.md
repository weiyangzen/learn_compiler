# Research: sources/bpf-next/drivers/power/supply/da9030_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/da9030_battery.c`
- DA9030 PMIC battery/charger driver built around ADC sampling, threshold-based charger control, delayed monitoring work, event notifiers, and an optional debugfs dump of raw charger/ADC state.
- Core symbols are `struct da9030_charger`, the threshold conversion helpers, `da9030_charger_check_state()`, and `da9030_battery_event()`, which together enable/disable charging based on charger detect, VBAT/VCH thresholds, and temperature/fault events.
- It depends on DA903x MFD helpers plus board/platform data for battery info, thresholds, charge settings, and optional low/critical callbacks; risks include reliance on platform-provided calibration, shared state touched from work and notifier paths without explicit locking, and visible unit-conversion mismatches in debugfs reporting (`ichmax_res`/`vchmax_res` helpers look swapped).
