# Research: sources/binutils-gdb/sim/common/hw-instances.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-instances.h`
- Purpose: declares the device-instance abstraction and `struct hw_instance`.
- Important symbols: `hw_finish_instance_method`, creation/deletion APIs, instance I/O/seek callback types and macros, `hw_instance_call_method`, accessors like `hw_instance_hw` and `hw_instance_path`.
- Dependencies/integration: included by `hw-main.h`; intended for devices that expose file-like or firmware-service interfaces through instances.
- Risks/study notes: the interface is richer than the implementation shown in `hw-instances.c`, so callers need to check whether a given path is actually implemented.
