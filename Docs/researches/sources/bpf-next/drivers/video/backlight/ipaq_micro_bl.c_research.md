# Research: sources/bpf-next/drivers/video/backlight/ipaq_micro_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/ipaq_micro_bl.c`
Backlight driver for the iPAQ Atmel microcontroller, implemented as a thin message wrapper around the `ipaq-micro` MFD transport. `micro_bl_update_status()` formats a 3-byte `MSG_BACKLIGHT` payload `(instance, on/off, intensity)` and sends it synchronously. Dependencies are the parent `struct ipaq_micro`, `ipaq_micro_tx_msg_sync()`, and the backlight core with fixed `max_brightness = 255`. Study note: no readback path exists, so software brightness is write-only from the backlight framework’s perspective.
