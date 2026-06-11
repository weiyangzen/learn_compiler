# Research: sources/bpf-next/drivers/hwmon/shtc1.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/shtc1.c`
- Purpose: hwmon driver for SHTC1/SHTW1/SHTC3 temperature/humidity sensors with selectable blocking/nonblocking and high/low precision measurement modes.
- Important symbols: `struct shtc1_data` stores command choice, wait time, cached readings, and `shtc1_platform_data`; `shtc1_select_command()` maps chip/setup mode to the correct command bytes and nonblocking delay.
- Dependencies/integration: Probe verifies raw I2C support, reads and validates the ID register, consumes DT properties `sensirion,blocking-io` and `sensirion,low-precision` or platform data, and registers `temp1_input` and `humidity1_input`.
- Risks/study notes: No CRC checking is implemented on the 6-byte response; caching is mutex-protected and refreshed every `HZ/10`; chip variant differences mainly affect ID matching and nonblocking wait times.
