# Research: sources/bpf-next/drivers/auxdisplay/seg-led-gpio.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/seg-led-gpio.c`
Purpose: minimal GPIO-driven single-character 7-segment display driver. Important symbols are `struct seg_led_priv`, `seg_led_update()`, and the `linedisp_ops` that schedule immediate delayed work.

Dependencies/integration: depends on a GPIO array named `"segment"` with 7 or 8 descriptors and exposes one-character output through `linedisp_register()`. Risks/study notes: decimal point support is not implemented even if 8 GPIOs exist; segment ordering is entirely delegated to the default/custom `seg7` mapping.
