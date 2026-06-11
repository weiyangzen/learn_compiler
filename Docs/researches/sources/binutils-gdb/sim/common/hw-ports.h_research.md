# Research: sources/binutils-gdb/sim/common/hw-ports.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-ports.h`
- Purpose: public API for port descriptors, event delivery, and symbolic port naming.
- Important symbols: `struct hw_port_descriptor`, `hw_port_event_method`, `hw_port_event`, attach/detach/traverse helpers, and encode/decode routines.
- Dependencies/integration: consumed by device implementations to declare ports and emit/receive events.
- Risks/study notes: port numbers are model-defined integers; ranged descriptors (`name`, `number`, `nr_ports`) are what allow strings like `int0`/`int1`.
