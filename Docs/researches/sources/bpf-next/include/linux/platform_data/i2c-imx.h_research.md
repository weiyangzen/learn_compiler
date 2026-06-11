# Research: sources/bpf-next/include/linux/platform_data/i2c-imx.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-imx.h`
- Simple platform-data header for i.MX I2C controllers.
- Important symbol: `struct imxi2c_platform_data` with `bitrate`.
- Integration role: supplies desired bus speed to the MXC I2C driver.
- Risks/study notes: only bitrate is configurable here, so any other hardware quirks must be handled elsewhere.
