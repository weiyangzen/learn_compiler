# Research: sources/binutils-gdb/sim/common/sim-hrw.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-hrw.c`
- Purpose: thin generic hardware memory read/write entrypoints.
- Important symbols: `sim_read`, `sim_write`, `sim_core_read_buffer`, `sim_core_write_buffer`, `read_map`, `write_map`.
- Dependencies: core memory subsystem from `sim-main.h`.
- Integration role: provides the callbacks used by loaders and external accesses to move bytes through the simulator core mapping layer.
- Risks: no policy here beyond assertion; semantics entirely depend on core mapping and device hooks beneath `sim_core_*_buffer`.
- Study notes: useful as the narrowest API boundary between high-level loaders/syscalls and the core memory model.
