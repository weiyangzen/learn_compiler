# Research: sources/bpf-next/drivers/usb/common/ulpi.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/common/ulpi.c`
- Purpose: bus implementation for ULPI PHY devices, including device registration, matching, modalias generation, OF hookup, register debugfs, and driver registration helpers.
- Important symbols: exported `ulpi_read`, `ulpi_write`, `__ulpi_register_driver`, `ulpi_unregister_driver`, `ulpi_register_interface`, `ulpi_unregister_interface`; internal `ulpi_bus`, `ulpi_match`, `ulpi_read_id`, and `ulpi_regs` debugfs show function.
- Dependencies/config: relies on ULPI interfaces/IDs/register definitions, device model bus APIs, OF/ACPI, debugfs, and clock default setup.
- Integration role: controller drivers instantiate a `struct ulpi` with register ops; ULPI PHY drivers then bind on the custom `ulpi` bus via vendor/product match or OF match.
- Risks: device lifetime is spread across `device_register`, OF node refs, debugfs, and release callbacks; `ulpi_read_id()` tolerates missing IDs by falling back to OF module requests, so match behavior depends on firmware description quality.
- Study notes: the control plane is straightforward: create bus device, probe identity, register device, optionally expose register dump. This is infrastructure, not PHY policy.
