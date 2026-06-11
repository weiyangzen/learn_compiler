# Research: sources/binutils-gdb/sim/aarch64/memory.h

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/memory.h`
Purpose: declares the AArch64 memory accessor API and exposes the fixed stack-top constant used by the simulator runtime.

Important symbols/configuration:
- Typed load/store declarations for signed/unsigned 8/16/32/64-bit values plus `FRegister` 128-bit transfers.
- Block/pointer accessors: `aarch64_get_mem_blk`, `aarch64_get_mem_ptr`.
- Process layout helpers: `aarch64_get_heap_start`, `aarch64_get_stack_start`.
- `#define STACK_TOP 0x07FFFF00` fixes the initial stack ceiling.

Dependencies:
- Includes `simulator.h` for `sim_cpu` and `FRegister`.

Integration role:
- Interface layer between execution logic and the sim-core-backed implementation in `memory.c`.

Risks:
- The hardcoded `STACK_TOP` is a simulator policy choice, not dynamically derived from target ABI or loaded image layout.
- Pointer-returning API exposes translated host memory directly; callers must respect simulator ownership/lifetime rules.

Study notes:
- Small but important for understanding guest address-space conventions in this backend.
