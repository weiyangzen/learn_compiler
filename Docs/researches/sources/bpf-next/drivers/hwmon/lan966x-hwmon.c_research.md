# Research: sources/bpf-next/drivers/hwmon/lan966x-hwmon.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/lan966x-hwmon.c`
- Purpose: platform hwmon driver for LAN966x, combining on-chip PVT temperature sensing with fan tach/PWM control.
- Important symbols/config: polynomial `poly_N_to_temp`, separate register blocks for PVT and fan control, `lan966x_hwmon_enable()`, and the PWM frequency quirk where hardware uses `(freq + 1)` despite datasheet wording.
- Dependencies/integration: platform resources named `"pvt"` and `"fan"`, regmap MMIO, clock framework, polynomial helper, DT match `"microchip,lan9668-hwmon"`, and hwmon `with_info`.
- Risks: temperature reads return `-ENODATA` until `SENSOR_STAT_DATA_VALID`; PVT clock divisor is derived from current clock rate with no explicit range validation beyond field packing; behavior intentionally diverges from datasheet for PWM frequency encoding.
- Study notes: probe flow is linear and clean: get clock, build two regmaps, enable continuous sampling with a managed cleanup action, then register hwmon. The integerized polynomial is the key conversion logic.
