# Research: sources/binutils-gdb/sim/ppc/device_table.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/device_table.h`
Declares the callback vtables and descriptor types that define a device’s behavior. Key structures are `device_callbacks` and its sub-structs for init, address, IO, DMA, interrupt, conversion, instances, ioctl, and usage, plus `device_descriptor` and `device_instance_callbacks`. Integration role is ABI-like: every device implementation must populate this shape to plug into `device.c` and `device_table.c`. Study notes: it also exports reusable generic/passthrough helpers and includes `hw.h`, making it the compile-time registry boundary for built-in hardware.
