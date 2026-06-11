# Research: sources/bpf-next/drivers/hwmon/iio_hwmon.c

Source group: `group-001885-2bec64a69f0d`
Grouped report: `Docs/researches/groups/group-001885-2bec64a69f0d_research.md`

## `sources/bpf-next/drivers/hwmon/iio_hwmon.c`
- Purpose: bridge driver that republishes IIO consumer channels as hwmon attributes, mainly for simple platform compositions.
- Important symbols/config: `struct iio_hwmon_state` stores acquired channels and built attribute arrays; supported channel types are limited to voltage, temperature, current, power, and relative humidity; power gets an explicit mW->uW scale via `iio_read_channel_processed_scale(..., 1000)`.
- Dependencies/integration: depends on the IIO consumer API (`devm_iio_channel_get_all`, `iio_get_channel_type`, `iio_read_channel_processed*`) and registers a single hwmon device with one `*_input` plus optional `*_label` per channel.
- Risks/study notes: probe fails outright on any unsupported IIO channel type; units are assumed to already match hwmon conventions except for power, and the file comment explicitly calls that out as something that must be validated for new channel types.
