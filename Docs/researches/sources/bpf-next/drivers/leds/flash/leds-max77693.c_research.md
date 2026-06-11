# Research: sources/bpf-next/drivers/leds/flash/leds-max77693.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-max77693.c`
- Purpose: flash-cell driver for the MAX77693 MFD, supporting one or two flash outputs, optional current sharing across both channels, LED flash class registration, and V4L2 external strobe control.
- Important symbols/configuration: `struct max77693_led_device` centralizes shared regmap state, current caps, mode flags, timeout cache, and joint-output policy. `struct max77693_sub_led` carries per-output classdev/V4L2 state. Core helpers include `max77693_set_mode_reg()`, `max77693_add_mode()/clear_mode()`, current distribution helpers, and DT parsing of `led-sources`.
- Dependencies/integration: platform child of the MAX77693 MFD; uses parent regmap and private register definitions from MAX77693 headers. Each LED child binds to one or both hardware outputs through `led-sources`, then registers as a flash-class device plus optional `v4l2_flash`.
- Risks/study notes: this file has the richest shared-state logic in the subset. Joint-output mode changes allowed modes and current distribution semantics substantially, so any bug there affects both channels. DT parsing permits one logical LED spanning both outputs. Fault reporting is cached on strobe rather than recomputed on every query.
