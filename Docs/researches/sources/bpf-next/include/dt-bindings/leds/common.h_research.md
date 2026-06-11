# Research: sources/bpf-next/include/dt-bindings/leds/common.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/leds/common.h`
Purpose: shared LED DT binding vocabulary. It defines trigger type/boost enums, standardized color IDs (`LED_COLOR_ID_*`, with `LED_COLOR_ID_MAX` as a sentinel), and standardized function strings like `"power"`, `"status"`, `"kbd_backlight"`, `"wlan-5ghz"`. No includes; this is a cross-driver ABI surface for DT naming. Risks/study notes: the string macros are effectively stable ABI, and `LED_COLOR_ID_MAX` is a bound marker rather than a real color.
