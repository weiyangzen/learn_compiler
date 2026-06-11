# Research: sources/bpf-next/drivers/leds/leds-mc13783.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-mc13783.c`
- Purpose: shared platform LED driver for Freescale/NXP MC13783, MC13892, and MC34708 PMIC families.
- Important symbols/config: `mc13xxx_led_devtype`, per-chip `*_led_devtype` tables, `mc13xxx_max_brightness()`, DT helper `mc13xxx_led_probe_dt()`.
- Core behavior: `mc13xxx_led_set()` computes register index and bit shift from logical LED ID and updates the relevant LED control register via `mc13xxx_reg_rmw`.
- Integration role: one platform driver keyed by `platform_device_id.driver_data` to select device-specific LED ranges/register bases; supports both legacy platform data and DT child parsing under parent `leds` node.
- Dependencies: `linux/mfd/mc13xxx.h`, platform data structures, direct register write APIs from the PMIC core.
- Risks/study notes: LED-to-register mapping is entirely hard-coded in large switch statements; invalid IDs hit `BUG()`, so data/model mismatch is fatal.
