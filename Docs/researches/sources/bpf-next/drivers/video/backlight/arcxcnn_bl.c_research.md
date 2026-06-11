# Research: sources/bpf-next/drivers/video/backlight/arcxcnn_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/arcxcnn_bl.c`
- I2C backlight driver for Arctic Sand ARCxCnnnn devices, supporting internal dimming mode and DT-configurable LED-string routing and analog parameters.
- Core flow: `arcxcnn_set_brightness()` splits a 12-bit brightness value across LSB/MSB current registers; `arcxcnn_parse_dt()` converts optional DT properties like `default-brightness` and `led-sources` into a small platform-data struct; probe resets the chip, seeds register defaults, writes config registers, then registers the backlight.
- Risks/study notes: DT parsing silently falls back to chip power-on defaults for many fields, and `led-sources` values are converted directly into bit positions with little bounds checking beyond array length; power state is approximated via `bl->props.power` mapped to the standby bit.
