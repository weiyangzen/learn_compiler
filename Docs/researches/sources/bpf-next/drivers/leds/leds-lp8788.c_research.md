# Research: sources/bpf-next/drivers/leds/leds-lp8788.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp8788.c`
- Purpose: platform driver for the keyboard/key LED backed by LP8788 ISINK hardware within an MFD.
- Important symbols/config: `struct lp8788_led`, `struct lp8788_led_config`, `default_led_config`, `MAX_BRIGHTNESS = LP8788_ISINK_MAX_PWM`.
- Core behavior: `lp8788_led_init_device()` programs scale and current output for a selected ISINK channel; `lp8788_brightness_set()` writes PWM for ISINK1/2/3 and toggles sink enable when brightness crosses zero.
- Integration role: child driver under the LP8788 MFD, pulling parent `struct lp8788 *` and optional `lp8788_led_platform_data`.
- Dependencies: `linux/mfd/lp8788.h`, `lp8788-isink.h`, LED class framework, platform bus.
- Risks/study notes: only ISINK 1..3 are accepted in brightness setting; unsupported `isink_num` returns `-EINVAL`. Locking is per LED instance, not global to all LP8788 consumers.
