# Research: sources/binutils-gdb/sim/common/hw-base.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-base.h`
- Purpose: declares the foundational hardware lifecycle and subsystem hook APIs.
- Important symbols: `hw_create`, `hw_finish`, `hw_delete`, `set_hw_delete`, plus `create_*`/`delete_*` declarations for alloc, ports, properties, events, handles, and instances.
- Dependencies/integration: included by low-level implementation files that manage `struct hw` internals.
- Risks/study notes: this header defines lifecycle boundaries, but many actual semantics live in `hw-device.h` and the subsystem sources.
