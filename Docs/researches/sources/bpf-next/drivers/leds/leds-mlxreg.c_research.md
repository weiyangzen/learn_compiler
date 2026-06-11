# Research: sources/bpf-next/drivers/leds/leds-mlxreg.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-mlxreg.c`
- Purpose: Mellanox regmap-backed LED driver using generic platform data (`mlxreg_core_platform_data`).
- Important symbols/config: solid/blink color codes, `mlxreg_led_data`, `mlxreg_led_priv_data`, capability handling via `MLXREG_LED_CAPABILITY_CLEAR`.
- Core behavior: `mlxreg_led_store_hw()` and `_get_hw()` update/read nibble-encoded LED state in parent registers using regmap plus `rol32`/`ror32` bit placement; blink only supports solid/3 Hz/6 Hz hardware patterns.
- Integration role: generic platform driver consuming prebuilt platform data, typically from other Mellanox board code.
- Dependencies: `linux/platform_data/mlxreg.h`, regmap, platform bus.
- Risks/study notes: LED color is inferred from `label` substrings (`red`, `orange`, `amber`, else green); capability bits overload the `bit` field with both capability flag and nibble offset, so correctness depends on external pdata construction.
