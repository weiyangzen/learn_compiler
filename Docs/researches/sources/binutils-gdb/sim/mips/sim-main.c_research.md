# Research: sources/binutils-gdb/sim/mips/sim-main.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/sim-main.c`
Inline implementation file for core MIPS memory access, instruction fetch, cache/sync stubs, and pending-write draining.

Important symbols/configuration:
- `load_memory` / `store_memory` normalize aligned/misaligned core accesses, trace them, and handle endian lane placement
- `ifetch32` / `ifetch16` model instruction fetch via the same memory machinery
- `cache_op` and `sync_operation` are mostly placeholders/stubs
- `pending_tick` drains delayed register writes from the fixed pending-write queue

Dependencies/integration:
- Included through `sim-main.h` when `H_REVEALS_MODULE_P (SIM_MAIN_INLINE)` is true
- Uses many macros/state fields from `sim-main.h`: endianness, access lengths, tracing, pending slots, exception helpers
- Bridges generated semantics to the lower-level `sim_core_read_*` / `sim_core_write_*` APIs

Risks:
- Cache behavior is largely unimplemented; many operations only warn or fault
- Boundary checks abort on accesses crossing natural alignment windows
- `pending_tick` mutates raw destinations via stored pointers; correctness depends on queue discipline elsewhere

Study notes:
- This is the concrete backend behind `LoadMemory`, `StoreMemory`, `IMEM16`, `IMEM32`, and `PENDING_TICK`
- Endian/reverse-endian handling is centralized here
