# Research: sources/bpf-next/drivers/gpio/gpio-arizona.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-arizona.c`
- Purpose: GPIO interface for Wolfson/Cirrus Arizona-class audio codecs, with PM-runtime-aware handling for persistent/input lines.
- Important symbols/config: template chip supports get/set and direction changes against `ARIZONA_GPIO1_CTRL + offset`; `gpiochip_line_is_persistent()` is used to decide whether changing direction should interact with autosuspend; `get()` may resume the device and drop regcache for physical reads of input pins.
- Dependencies/integration/risk/study notes: tightly coupled to `struct arizona`, its regmap, runtime PM, and variant IDs; probe chooses `ngpio` by codec type and optionally honors `pdata->gpio_base`; study notes should focus on cache vs live-register behavior and why outputs can be read without forcing resume.
