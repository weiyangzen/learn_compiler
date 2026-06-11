# Research: sources/bpf-next/include/linux/platform_data/i2c-ocores.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-ocores.h`
- Platform-data for the OpenCores I2C controller driver.
- Important symbols: `struct ocores_i2c_platform_data` with register stride/width, input and bus clocks, endianness, and a static `i2c_board_info` device list.
- Integration role: board/platform code supplies controller register geometry and optionally child devices connected to the bus.
- Risks/study notes: clock values are in kHz and register geometry is driver-critical; wrong values will break timing or MMIO access. The attached device list is static legacy enumeration, so lifetime and accuracy of `devices` matter.
