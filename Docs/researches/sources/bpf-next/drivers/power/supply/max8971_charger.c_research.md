# Research: sources/bpf-next/drivers/power/supply/max8971_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max8971_charger.c`
Purpose: I2C charger driver for MAX8971 with writable charger/input limits, sysfs tuning, and optional extcon-based cable-type policy. `struct max8971_data` combines regmap fields, a `power_supply`, optional extcon linkage, delayed work, and cached configuration knobs (`fchgt`, `tofft`, `toffs`); `max8971_update_config()` unlocks protected registers, writes timing/topoff settings, and relocks. Property getters decode charger state, charge type, health, online/present, USB type, and current limits; cable classification in `max8971_extcon_evt_worker()` chooses default charge/input currents based on extcon states. Integration spans regmap, power-supply attribute groups, IRQ handling, OF graph lookup of a remote extcon node, and PM resume waking the threaded IRQ.

Risks/study notes: charger-present tracking is driven by `MAX8971_REG_CHGINT` bit 0 on IRQ, so if hardware state changes without an interrupt the cached `present` value may lag until resume or another event. The extcon policy hardcodes current levels by cable class and does not consult external USB PD/BC1.2 negotiation logic beyond extcon states.
