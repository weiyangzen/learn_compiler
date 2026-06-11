# Research: sources/bpf-next/drivers/power/supply/axp288_charger.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/axp288_charger.c`
- Purpose: x86/ACPI-oriented charger driver for the AXP288 PMIC, with USB charger-current selection, OTG/vbus-path control, extcon-based charger-type handling, and a cached power-supply view.
- Important symbols/configuration: `struct axp288_chrg_info` combines regmap state, charger caches, mutex protection, OTG notifier/work, and charger-type notifier/work; helpers such as `axp288_charger_set_cc()`, `_set_cv()`, `_set_vbus_inlmt()`, and `_enable_charger()` write directly to AXP20x charger registers.
- Dependencies: ACPI quirk helpers, IOSF MBI P-unit access blocking, extcon for charger-type and USB-host notifications, DMI quirks, parent `axp20x_dev` regmap/regmap-IRQ, and power-supply core.
- Integration role: `probe()` only binds on systems where native Linux drivers should replace ACPI AC/battery handling, initializes charger hardware policy, registers one USB-type power supply, subscribes to extcon events, and requests a bank of charger interrupts.
- Risks/study notes: behavior is heavily platform-specific, especially the HP Pavilion x2 Type-C DMI workaround that forces 3 A input current and re-enables the VBUS path; property reads are cache-based with a 60-second refresh window unless IRQs/extcon events invalidate the cache.
