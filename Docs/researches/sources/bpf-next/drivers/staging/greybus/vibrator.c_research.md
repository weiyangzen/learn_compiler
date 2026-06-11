# Research: sources/bpf-next/drivers/staging/greybus/vibrator.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/greybus/vibrator.c`
- Purpose: Greybus vibrator protocol driver exposing a sysfs device/class with a writable `timeout` attribute.
- Key symbols: `struct gb_vibrator_device`, `turn_on()`, `turn_off()`, delayed worker `gb_vibrator_worker()`, `DEVICE_ATTR_WO(timeout)`.
- Dependencies/integration: older Greybus bundle driver style, not `gbphy`; uses Greybus connection enable/disable plus bundle runtime PM helpers; creates a `vibrator` class device with a dynamically allocated minor via `ida`.
- Risks/study notes: user API is just timeout-based on/off; delayed work cancellation on re-enable/disconnect is important to avoid duplicated OFF commands; there is no richer input/force-feedback integration visible here.
