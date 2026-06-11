# Research: sources/bpf-next/include/linux/mod_devicetable.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mod_devicetable.h`
- Canonical definition of device-ID table structs emitted into modules for userspace alias generation and in-kernel matching. Covers a very large set of buses/subsystems: PCI, USB, HID, ACPI, OF, I2C, SPI, MDIO, platform, MHI, DFL, and many more.
- Important contract: the opening comment requires `scripts/mod/file2alias.c` to stay in sync. Struct field layout is effectively tooling ABI for module alias extraction.
- Integration role: drivers declare `MODULE_DEVICE_TABLE()` data with these structs; build scripts and bus matchers consume them. `kernel_ulong_t` is used repeatedly as driver-private payload storage.
- Risks/study notes: this file is high-risk for silent tooling breakage because many structs are parsed outside the C type system. Layout-sensitive attributes like `packed`, explicit fixed-size strings, and modalias format macros matter.
