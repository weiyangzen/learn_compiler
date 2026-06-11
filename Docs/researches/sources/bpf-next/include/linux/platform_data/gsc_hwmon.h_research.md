# Research: sources/bpf-next/include/linux/platform_data/gsc_hwmon.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/gsc_hwmon.h`
- Platform-data for GSC hwmon/ADC channels.
- Important symbols: `enum gsc_hwmon_mode`, `struct gsc_hwmon_channel`, and `struct gsc_hwmon_platform_data` with a counted flexible array `channels[] __counted_by(nchannels)`.
- Integration role: board code describes each measured register/channel, voltage scaling parameters, and global ADC/fan settings for the hwmon driver.
- Risks/study notes: the counted flexible-array annotation is ABI-relevant and helps bounds checking, but it assumes `nchannels` is correct. Voltage interpretation depends on `mvoffset` and divider values being board-accurate.
