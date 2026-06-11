# Research: sources/bpf-next/include/linux/ipack.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ipack.h`
Purpose: core IndustryPack bus API, defining device/driver/bus objects plus registration and lifecycle entry points. Important symbols/config: IDPROM offsets, vendor/device constants, `enum ipack_space`, `struct ipack_device`, `ipack_driver`, `ipack_bus_ops`, and helpers/macros like `DEFINE_IPACK_DEVICE_TABLE`, `IPACK_DEVICE`, `ipack_get_carrier()`, `ipack_put_carrier()`. Dependencies: generic device model, module refcounting, IRQ callbacks, and a separate `struct ipack_device_id` from `mod_devicetable.h`; integration role is as the contract between carrier-board drivers and mezzanine-module drivers. Risks/study notes: comments highlight ownership/refcount rules around `ipack_device_init()`/`ipack_device_add()` and warn about carrier-dependent endianness, so misuse is likely around lifetime and direct MMIO assumptions.
