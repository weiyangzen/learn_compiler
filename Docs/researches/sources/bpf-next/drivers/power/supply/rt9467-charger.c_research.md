# Research: sources/bpf-next/drivers/power/supply/rt9467-charger.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/rt9467-charger.c`
- Purpose: Richtek RT9466/RT9467 charger driver exposing a USB `power_supply`, OTG regulator, ADC-backed telemetry, BC1.2 USB type reporting, AICL support, and regmap-IRQ-driven event handling.
- Important symbols/config: `struct rt9467_chg_data`; `rt9467_ranges[]` drives most selector/value conversions; `rt9467_chg_fields[]` defines the register-field ABI; `rt9467_do_charger_init()` performs initial policy setup; `rt9467_run_aicl()` triggers hardware AICL and waits for completion.
- Dependencies/integration: I2C regmap, regmap-field bulk alloc, regmap IRQ chip, regulator framework for OTG, power-supply sysfs attributes (`sysoff_enable`), and GPIOs for charge-enable / optional OTG enable parsing.
- Risks: ADC scaling is nontrivial and partly dynamic; the `RT9467_ADC_IBAT` conversion has a visible scale jump to `500000` in the high-current case, which looks suspicious next to the surrounding `28500/31500` factors and deserves source/datasheet verification; AICL depends on a completion signaled from IRQ `RT9467_IRQ_CHG_AICLM`, so IRQ wiring failures become user-visible timeouts.
- Study notes: separate “register field/range” plumbing from policy. The driver’s public API mostly maps to range helpers, while the more device-specific behavior lives in IRQ handlers (`statc`, `usb_state`, `wdt`, `aiclmeas`) and the ADC path.
