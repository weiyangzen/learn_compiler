# Research: sources/bpf-next/drivers/leds/flash/leds-mt6360.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-mt6360.c`
- Purpose: Mediatek MT6360 LED driver covering plain current-sink LEDs, multicolor RGB composition, and dual flash LEDs with LED flash class and V4L2 support.
- Important symbols/configuration: `struct mt6360_priv` owns the shared regmap, mutex, usage bitmaps, and flexible array of `struct mt6360_led`. The union inside `struct mt6360_led` lets one object act as plain LED, multicolor LED, or flash LED. Flash control uses `fled_strobe_used` and `fled_torch_used` to serialize access to the shared flash engine.
- Dependencies/integration: platform child of an MFD/PMIC exposing regmap. Child fwnodes determine mode via `color` and `reg`; RGB and multicolor nodes can aggregate ISNK1-3 into a virtual multicolor LED. Flash nodes register both LED flash class and V4L2 flash devices.
- Risks/study notes: one hardware flash engine serves both flash channels, so concurrent torch/strobe is rejected in software. `_mt6360_flash_brightness_set()` is split from the public `flash_brightness_set()` to avoid framework-side spikes while still programming hardware during strobe transitions. Multicolor registration marks consumed channels in `leds_active`, making child-node layout important.
