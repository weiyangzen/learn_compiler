# Research: sources/binutils-gdb/sim/aarch64/memory.c

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/memory.c`
Purpose: implements simulator memory read/write helpers, block/pointer access, trap-on-invalid-memory behavior, and basic heap/stack layout helpers.

Important symbols/configuration:
- `FETCH_FUNC64`, `FETCH_FUNC32`, `STORE_FUNC` macro families generate typed unaligned accessors for 8/4/2/1-byte loads/stores.
- Accessors use `sim_core_read_unaligned_*` / `sim_core_write_unaligned_*` with `read_map` / `write_map`.
- `aarch64_get_mem_long_double` / `aarch64_set_mem_long_double` move 128-bit FP/vector values as two 64-bit chunks.
- `aarch64_get_mem_blk` reads a buffer and halts with `SIM_SIGBUS` on short read.
- `aarch64_get_mem_ptr` translates guest address to host pointer, halting on failure.
- `STACK_TOP` policy is consumed here for stack/heap placement; heap base comes from symbol `"end"` or `"_end"` or falls back below the stack.

Dependencies:
- Includes `memory.h`, `simulator.h`, `sim-core.h`, `sim-signal.h`, `libiberty.h`.
- Uses `TRACE_MEMORY`, `sim_engine_halt`, `sim_io_eprintf`, `trace_sym_value`, `CPU_STATE`, `aarch64_get_PC`.

Integration role:
- Shared memory abstraction for load/store execution and runtime support such as `sbrk` assumptions.

Risks:
- Comments explicitly note alignment faults controlled by `SCTRLR_ELx.A` are not modeled; all accesses use unaligned helpers.
- `aarch64_get_mem_blk` zeroes the whole destination buffer on partial read before halting, which may hide the extent of successful partial transfer during debugging.
- Heap-start discovery depends on linker symbols `"end"`/`"_end"`; fallback behavior is heuristic.
- `aarch64_get_stack_start` logs oversized executables via `mem_error` but still returns `STACK_TOP`; no immediate halt is visible here.

Study notes:
- This file shows the simulator favors permissive memory behavior and delegates most faulting to generic sim-core.
- Heap/stack policy matters for semihosting/libgloss interactions even though syscall code is not shown.
