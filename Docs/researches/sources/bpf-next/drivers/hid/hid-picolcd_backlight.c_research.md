# Research: sources/bpf-next/drivers/hid/hid-picolcd_backlight.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-picolcd_backlight.c`
- Purpose: PicoLCD backlight class-device support, exposing LCD brightness/power through the backlight subsystem.
- Important symbols/config: `picolcd_set_brightness()` writes `REPORT_BRIGHTNESS` if the report shape is exactly one 8-bit field/count 1; it tracks both `lcd_brightness` and `lcd_power`. `picolcd_blops` wires `update_status` and `get_brightness`.
- Dependencies/integration: depends on `picolcd_out_report()` from core and `struct picolcd_data`; registered from `picolcd_probe_lcd()` and resumed/suspended through exported helper functions.
- Risks/study notes: brightness writes are skipped only when `PICOLCD_FAILED` is set; otherwise they happen under `data->lock`. The code trusts report layout validation at init/resume time, so descriptor drift would fail fast with `-EINVAL`.
