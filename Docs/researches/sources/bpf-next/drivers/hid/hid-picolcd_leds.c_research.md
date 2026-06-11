# Research: sources/bpf-next/drivers/hid/hid-picolcd_leds.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-picolcd_leds.c`
- Purpose: exposes PicoLCD general-purpose output bits as 8 LED class devices.
- Important symbols/config: `picolcd_leds_set()` writes `REPORT_LED_STATE` with bitpacked `data->led_state`; each LED is named `"<dev>::GPO<n>"`, `max_brightness = 1`, and toggles one bit via `picolcd_led_set_brightness()`.
- Dependencies/integration: initialized by core after framebuffer/backlight/LCD setup; restore path is `picolcd_leds_set()` from reset/resume logic.
- Risks/study notes: LED objects are heap-allocated individually and manually freed on exit/error. Brightness setters immediately emit HID requests, so repeated userspace LED toggling directly drives transport traffic.
