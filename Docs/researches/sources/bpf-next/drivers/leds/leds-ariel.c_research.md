# Research: sources/bpf-next/drivers/leds/leds-ariel.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-ariel.c`
- Purpose: EC-regmap driver for three status LEDs on the Dell Wyse 3020 (“Ariel”).
- Important symbols/config: EC indices `EC_BLUE_LED`/`AMBER`/`GREEN`, status values `OFF/STILL/FADE/BLINK`, `ariel_led_get()`/`set()`, and fixed blink behavior via `ariel_blink_set()`.
- Integration/risks/study notes: depends on parent `ec_ram` regmap and registers three standard LED class devices. Blink is coarse: anything with both delays nonzero becomes a fixed 500ms/500ms hardware blink.
