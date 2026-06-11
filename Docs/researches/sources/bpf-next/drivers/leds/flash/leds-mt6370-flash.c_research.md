# Research: sources/bpf-next/drivers/leds/flash/leds-mt6370-flash.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-mt6370-flash.c`
- Purpose: MT6370 flash-only driver for one or two flash channels, including joint-output mode and V4L2 external strobe support.
- Important symbols/configuration: `struct mt6370_priv` mirrors MT6360’s shared-engine bookkeeping with `fled_strobe_used`, `fled_torch_used`, and `leds_active`. `struct mt6370_led` wraps a single `led_classdev_flash`; `MT6370_LED_JOINT` represents a logical LED spanning both outputs. Helper `_mt6370_flash_brightness_set()` splits flash current across channels in joint mode.
- Dependencies/integration: platform child with parent regmap; child fwnodes use `led-sources` to bind one or both hardware outputs. Each child registers via `devm_led_classdev_flash_register_ext()` and, if enabled, `v4l2_flash_init()`.
- Risks/study notes: unlike MT6360, there is no remove callback; resource cleanup relies on devm and explicit V4L2 release actions. The bookkeeping bitmaps use `BIT(led->led_no)`, and `led_no == MT6370_LED_JOINT` maps to bit 2 rather than per-channel bits, so joint-mode state is logically separate from channel-use tracking. Current splitting uses integer division and remainder, so channel asymmetry of one step is expected.
