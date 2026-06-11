# Research: sources/bpf-next/drivers/hid/hid-goodix-spi.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-goodix-spi.c`
Purpose: SPI transport driver that instantiates a synthetic HID device for Goodix GT7986U touchscreen firmware.

- Important symbols/config: register/address constants define the device protocol; `struct goodix_hid_desc` mirrors the on-device HID descriptor; `goodix_hid_ll_driver` supplies custom parse/start/open/raw_request hooks; `GOODIX_HID_STARTED` gates IRQ report delivery.
- Dependencies: SPI core, GPIO reset, threaded IRQs, HID low-level driver API, PM ops, ACPI/OF/SPI ID tables.
- Integration role: `goodix_spi_probe()` sets up SPI/GPIO/buffers, confirms the device, boots firmware, creates a `hid_device` via `goodix_hid_init()`, then wires IRQ-driven input reports through `goodix_hid_irq()`. Raw HID GET/SET REPORT operations are translated into device-specific command packets.
- Risks: heavy reliance on exact register protocol and length fields; `goodix_hid_get_raw_report()`/`set_raw_report()` use fixed local buffer sizes; IRQ path trusts package chaining and length fields after only basic checks; suspend/resume directly toggles IRQ and power command sequencing.
- Study notes: this is transport emulation rather than a normal HID USB/I2C driver. Read in order: SPI read/write helpers, HID ll callbacks, IRQ handler, probe path.
