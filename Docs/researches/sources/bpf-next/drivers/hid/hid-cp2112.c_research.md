# Research: sources/bpf-next/drivers/hid/hid-cp2112.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-cp2112.c`
- Purpose / integration: HID driver for the Silicon Labs CP2112 USB-to-SMBus bridge; exposes one `i2c_adapter`, one `gpio_chip` with polled IRQ emulation, and sysfs attributes for PROM-backed USB identity fields.
- Important symbols / dependencies: report ID enums and packed report structs model the device ABI; `struct cp2112_device` holds HID/I2C/GPIO state, shared buffer, waitqueue, and delayed work; main paths are `cp2112_i2c_xfer`, `cp2112_xfer`, `cp2112_raw_event`, `cp2112_probe`; depends on HID raw requests, I2C core, gpiolib/irqchip, sysfs, NLS UTF16 helpers, and USB string descriptor conventions.
- Risks: transfer completion is driven by one waitqueue plus atomic “avail” flags, so the design assumes only one status/read response in flight; I2C support intentionally rejects most multi-message transactions; GPIO IRQs are polling-based rather than hardware-driven; sysfs permission changes are intentionally racy and only advisory.
- Study notes: start with the `cp2112_wait` + `cp2112_raw_event` handshake, then follow how SMBus/I2C requests are serialized into HID reports; the sysfs attribute macros and `chmod_sysfs_attrs()` show how PROM programming state is surfaced to userspace.
