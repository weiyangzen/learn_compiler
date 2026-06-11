# Research: sources/bpf-next/include/linux/hid-over-spi.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hid-over-spi.h`
- Purpose: protocol definitions for HID-over-SPI transport.
- Important symbols: input/output report type enums, power states, packed input/output body headers, size macros, and `struct hidspi_dev_descriptor` with report lengths, fragment size, and identifiers.
- Dependencies/integration: uses `linux/bits.h` and `linux/types.h`; transport code will use the header masks (`HIDSPI_INPUT_HEADER_*`) and packed body structures to marshal SPI payloads.
- Risks: input header encodes report length in units of 4 bytes and supports fragmentation; consumers must respect fragment boundaries and sync constant checks. `struct hidspi_dev_descriptor` is not explicitly `__packed`, so layout depends on natural alignment matching the protocol expectation.
- Study notes: unlike HID-I2C, SPI protocol explicitly models fragmented input bodies and several response-specific report types, so parsing logic likely lives one layer above standard HID report handling.
