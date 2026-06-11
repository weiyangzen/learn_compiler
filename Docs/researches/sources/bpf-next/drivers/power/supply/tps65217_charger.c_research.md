# Research: sources/bpf-next/drivers/power/supply/tps65217_charger.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/tps65217_charger.c`
- Purpose/integration: TPS65217 mains charger driver registering `tps65217-charger`; configures charger NTC mode, monitors USB/AC presence via two IRQs or a polling kthread, and enables charging when `TPS65217_STATUS_ACPWR|USBPWR` are present.
- Key points/risks: `tps65217_enable_charging()` sets `CHG_EN` only when offline; `tps65217_charger_irq()` reads `STATUS` and `CHGCONFIG0`, updates `online`, and emits `power_supply_changed()` on state transitions. Probe returns early in polling mode without an initial explicit state check, so initial `online` may lag until first poll.
