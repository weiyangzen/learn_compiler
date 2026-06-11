# Research: sources/bpf-next/drivers/leds/leds-bd2606mvv.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-bd2606mvv.c`
- Purpose: I2C/regmap driver for Rohm `BD2606MVV`, exposing up to six LEDs where each adjacent pair shares a brightness register.
- Important symbols/config: `bd2606mvv_brightness_set()` writes pair brightness first, then per-LED power bits in `BD2606_REG_PWRCNT`; child `reg` selects LED number.
- Integration/risks/study notes: if both LEDs in a pair are described, `max_brightness` is forced to `1` to avoid ambiguous shared-brightness control. The probe keeps extra `fwnode_handle_get()` references and never drops them on success, so lifetime accounting deserves scrutiny.
