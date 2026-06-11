# Research: sources/bpf-next/drivers/acpi/acpica/rsserial.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsserial.c`
Purpose: conversion tables for GPIO, clock input, pin-function/config/group descriptors, pin-group function/config, and serial-bus subtypes (I2C/SPI/UART/CSI2).

Important symbols/configuration:
- `acpi_rs_convert_gpio`, `acpi_rs_convert_clock_input`.
- `acpi_rs_convert_pin_function`, `acpi_rs_convert_pin_config`, `acpi_rs_convert_pin_group`, `acpi_rs_convert_pin_group_function`, `acpi_rs_convert_pin_group_config`.
- Serial-bus subtype tables: `acpi_rs_convert_i2c_serial_bus`, `...spi...`, `...uart...`, `...csi2...`.

Dependencies:
- Variable-length handling uses specialized opcodes implemented in `rsmisc.c` and data movers in `rsutils.c`.
- Dispatch via subtype tables in `rsinfo.c`.

Integration role:
- Extends ACPICA resource support to modern firmware descriptors with embedded offset tables, optional strings, vendor blobs, and subtype-specific fields.

Risks:
- These descriptors depend heavily on internal AML offsets (`pin_table_offset`, `vendor_offset`, `res_source_offset`, `type_data_length`); malformed firmware can produce complex failure modes.
- GPIO conversion reuses `int_flags` bits differently depending on connection semantics, so interpreting mixed fields requires care.
- Serial-bus common/type-specific split means subtype tables must stay consistent with common struct layout.

Study notes:
- GPIO-style opcodes are reused for several pin descriptors, showing abstraction over shared AML layout patterns.
- Serial-bus converters illustrate ACPICA’s layered model: common serial-bus fields first, then subtype-specific flags and payload.
