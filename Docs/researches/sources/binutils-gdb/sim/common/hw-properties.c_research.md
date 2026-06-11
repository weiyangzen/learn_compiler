# Research: sources/binutils-gdb/sim/common/hw-properties.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-properties.c`
- Purpose: stores, updates, and decodes typed device properties in an Open Firmware-like style.
- Important symbols: internal `struct hw_property_data`, generic add/set helpers, typed APIs for arrays/booleans/integers/regs/ranges/strings, and duplicate-property support.
- Dependencies/integration: central configuration store for `hw-tree.c` parsing and for device finish-time property reads such as `reg`, `interrupt-ranges`, and `poll?`.
- Risks/study notes: `create_hw_property_data` and `delete_hw_property_data` are empty because cleanup relies mostly on per-device allocation, but property names are allocated with plain `strdup`, so they are not reclaimed here; duplicate adds silently do nothing, which can mask config mistakes.
