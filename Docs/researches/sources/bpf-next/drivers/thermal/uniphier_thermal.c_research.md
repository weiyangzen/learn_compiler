# Research: sources/bpf-next/drivers/thermal/uniphier_thermal.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/uniphier_thermal.c`
- Purpose: Socionext UniPhier thermal driver using syscon/regmap-backed sensor blocks and thermal-of registration.
- Important symbols: register definitions for PVT control, alert setup, TMOD/TMODCOEF; `struct uniphier_tm_soc_data`, `struct uniphier_tm_dev`; init/enable/disable helpers; temp read callback `uniphier_tm_get_temp()`; IRQ pair `uniphier_tm_alarm_irq()` / thread; trip walker callback `uniphier_tm_trip_walk_cb()`; OF match table for PXS2/LD20/PXS3/NX1.
- Dependencies: regmap/syscon, platform/OF, thermal core. Uses `thermal_zone_for_each_trip()` from the thermal trip helper file.
- Integration role: reads critical and alert trips from the registered thermal zone, programs up to three hardware alert channels, and updates the thermal zone on alarms.
- Risks: `alert_en` has only three slots and `uniphier_tm_trip_walk_cb()` increments `index` without a visible bound check, so too many configured trips could overflow the array/register programming scheme. Probe only validates that a critical trip exists and is `<= 120C`.
- Study notes: calibration comes either from non-zero `TMODCOEF` or fallback DT property `socionext,tmod-calibration`; temperature is sign-extended from a 9-bit TMOD field.
