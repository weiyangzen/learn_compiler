# Research: sources/binutils-gdb/sim/common/hw-device.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-device.h`
- Purpose: primary hardware object API and `struct hw` definition.
- Important symbols: relationship/name/data macros (`hw_parent`, `hw_name`, `hw_data`, etc.), callback typedefs and setters for reset, bus attach/detach, MMIO, DMA, unit translation, ioctl, tracing, and abort/halt helpers; full `struct hw` layout.
- Dependencies/integration: included transitively by `hw-main.h` and used by all device implementations.
- Risks/study notes: the API is macro-heavy and thin over raw struct fields, so misuse is easy if callback initialization is skipped; many defaults are installed by `hw-base.c` and abort on use.
