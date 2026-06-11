# Research: sources/bpf-next/drivers/iio/light/acpi-als.c

Source group: `group-001952-38da0ee56b81`
Grouped report: `Docs/researches/groups/group-001952-38da0ee56b81_research.md`

## `sources/bpf-next/drivers/iio/light/acpi-als.c`
- Purpose: ACPI0008 ambient light sensor driver exposing one `IIO_LIGHT` channel plus timestamp, with both direct reads and triggered-buffer capture via ACPI notifications.
- Important symbols/config: `_ALI` is the only ACPI method actually read; `acpi_als_channels[]`, `acpi_als_read_raw()`, `acpi_als_notify()`, and `acpi_als_trigger_handler()` define the ABI. Probe allocates an IIO trigger, makes it the device trigger by default, sets up a triggered buffer, and installs an ACPI notify handler.
- Dependencies/integration/risk notes: depends on ACPI platform enumeration and IIO triggered-buffer infrastructure. Integration is straightforward: notification `0x80` causes `iio_trigger_poll_nested()` when the buffer is enabled and the device uses its own trigger. Risk/study point: the driver advertises only illuminance despite comments noting ACPI can expose more properties; `RAW` and `PROCESSED` are identical for ABI compatibility.
