# Research: sources/binutils-gdb/sim/common/sim-core.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-core.c`
- Purpose: core memory subsystem implementing mapped RAM/device regions, per-access maps, XOR-endian translation, and variable/fixed-size memory I/O.
- Important symbols: module hooks `sim_core_install/init/uninstall`, mapping helpers, `sim_core_attach/detach`, `sim_core_read_buffer/write_buffer`, `sim_core_xor_read_buffer/write_buffer`, `sim_memory_map`, and generated fixed-width accessors via `sim-n-core.h`.
- Dependencies/integration: tied into `STATE_CORE` and per-CPU `CPU_CORE`; uses `sim_engine_halt` for faults, optional `sim-hw` callbacks for device-backed mappings, and XML memory-map output for GDB.
- Risks: CPU-specific attach/detach is explicitly unimplemented; modulo validation appears to reject small powers of two by using `sizeof(uint64_t)` as a floor-like threshold; `sim_core_xor_write_buffer` calls `sim_core_read_buffer` in its transfer path, which looks like a write-path bug.
- Study notes: mappings are ordered by `level` then address range; raw memory regions can auto-allocate aligned backing storage, while device mappings leave storage to callback handlers.
