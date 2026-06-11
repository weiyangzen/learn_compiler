# Research: sources/binutils-gdb/sim/common/hw-properties.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-properties.h`
- Purpose: declares the typed property model and property access APIs.
- Important symbols: `hw_property_type`, `struct hw_property`, `range_property_spec`, `reg_property_spec`, `string_property_spec`, and the add/find/set functions for each property family.
- Dependencies/integration: widely included through `hw-main.h`; encodes the simulator’s on-tree configuration ABI.
- Risks/study notes: integer/range/reg values are stored as big-endian cells, so call the typed accessors rather than reading raw arrays directly.
