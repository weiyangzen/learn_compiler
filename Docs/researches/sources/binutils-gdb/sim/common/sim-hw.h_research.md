# Research: sources/binutils-gdb/sim/common/sim-hw.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-hw.h`
- Purpose: public declarations for hardware-tree parsing/printing, abort helpers, and CPU/system hardware buffer transfers.
- Important symbols: `sim_hw_parse`, `sim_hw_print`, `sim_hw_abort`, `sim_cpu_hw_io_read_buffer`, `sim_cpu_hw_io_write_buffer`, `sim_hw_io_read_buffer`, `sim_hw_io_write_buffer`.
- Dependencies: simulator core types like `SIM_DESC`, `sim_cpu`, `sim_cia`, `unsigned_word`, and `ATTRIBUTE_*` macros.
- Integration role: header contract between generic simulator core/device code and target hardware modules.
- Risks: API exposes separate CPU-initiated and system-initiated I/O paths, so callers must choose correctly to preserve CPU/CIA context.
- Study notes: use this as the map of which helpers are intended for target code versus generic core internals.
