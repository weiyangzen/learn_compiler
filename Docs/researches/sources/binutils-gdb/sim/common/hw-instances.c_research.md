# Research: sources/binutils-gdb/sim/common/hw-instances.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-instances.c`
- Purpose: provides the skeleton for higher-level device instances layered on top of raw hardware devices.
- Important symbols: `struct hw_instance_data`, `set_hw_finish_instance`, `hw_instance_create`, `hw_instance_delete`, `hw_instance_call_method`, and default panic methods for read/write/seek.
- Dependencies/integration: uses the per-device allocator, simulator assertions, and handle database; instance creation registers an `ihandle` and then invokes the device-specific finish hook.
- Risks/study notes: major parts are stubbed or abort (`hw_instance_delete`, `hw_instance_call_method`, `hw_instance_interceed`), so this subsystem is only partially implemented in the visible code.
