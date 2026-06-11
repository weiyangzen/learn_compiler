# Research: sources/bpf-next/include/linux/leds-lp3944.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/leds-lp3944.h`
Platform-data header for the LP3944 LED controller. It provides LED index constants, status/type enums, per-LED config (`struct lp3944_led`), and a `struct lp3944_platform_data` holding up to eight LED definitions.

Its role is old-style static configuration for the controller driver. Risk is configuration mismatch between `leds_size` and populated array entries, and semantic differences between `LED` and `LED_INVERTED` types.
