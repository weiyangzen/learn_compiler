# Research: sources/bpf-next/include/linux/hid-over-i2c.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hid-over-i2c.h`
- Purpose: protocol definitions for HID-over-I2C transport.
- Important symbols: report/power/opcode enums, report packet header (`struct hidi2c_report_packet`), packet length helpers, command bit masks, and `struct hidi2c_dev_descriptor` describing register addresses and descriptor/report sizes.
- Dependencies/integration: depends on `linux/bits.h` and little-endian scalar types; intended for transport drivers that build command packets and parse the HID-I2C device descriptor directly from hardware.
- Risks: all fields are little-endian and packed; incorrect use of `HIDI2C_PACKET_LEN`/`HIDI2C_DATA_LEN` will desynchronize transfers. There is a duplicated `#define HIDI2C_CMD_OPCODE`, which is harmless here but signals maintenance sloppiness.
- Study notes: the protocol uses compact bit-packed command words plus an optional third byte for report IDs `>= 15`; that sentinel path is worth tracing in implementation files.
