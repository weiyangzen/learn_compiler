# Research: sources/bpf-next/drivers/input/joystick/pxrc.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/pxrc.c`
- Purpose: USB input driver for the Phoenix RC Flight Controller Adapter.
- Important symbols/config: single interrupt URB path `pxrc_usb_irq()` decodes 8-byte reports into six axes plus `ABS_MISC` and one `BTN_A`; `pxrc_open()/close()` submit/kill the URB and track `is_open` under `pm_mutex`.
- Dependencies/integration: USB interrupt endpoint discovery via `usb_find_common_endpoints()`, devm-managed allocations, input core, and suspend/resume/reset callbacks.
- Risks/study notes: report format is assumed to be exactly 8 bytes; resources are mostly devm-managed and disconnect is intentionally empty; open returns `-EIO` on any URB submit failure, hiding lower-level status detail.
