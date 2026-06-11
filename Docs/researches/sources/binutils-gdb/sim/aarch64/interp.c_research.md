# Research: sources/binutils-gdb/sim/aarch64/interp.c

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/interp.c`
Purpose: connects the AArch64 simulator core to the generic GDB/sim framework: process startup, symbol handling, register access, PC hooks, and top-level simulator open/run.

Important symbols/configuration:
- Symbol-table helpers: `remove_useless_symbols`, `compare_symbols`, `aarch64_get_func`.
- Inferior startup: `sim_create_inferior` initializes PC from `bfd_get_start_address`, refreshes argv/env copies, optionally filters/sorts symbols, and calls `aarch64_init`.
- Endian helpers: `get_le`, `put_le` marshal register values to/from debugger buffers as little-endian byte sequences.
- Register bridge: `aarch64_reg_get` and `aarch64_reg_set` translate simulator register numbers defined in `aarch64-sim.h`.
- PC bridge: `aarch64_pc_get`, `aarch64_pc_set`.
- Lifecycle: `sim_open`, `free_state`, `sim_engine_run`.

Dependencies:
- BFD and GDB/sim infrastructure: `bfd.h`, `sim/callback.h`, `sim/sim.h`, `gdb/signals.h`, `sim-main.h`, `sim-options.h`, `simulator.h`, `memory.h`.
- Uses framework allocation/configuration hooks such as `sim_state_alloc`, `sim_cpu_alloc_all_extra`, `sim_parse_args`, `sim_analyze_program`, `sim_config`, `sim_do_commandf`.
- Uses AArch64 core entry points like `aarch64_init`, `aarch64_run`, `aarch64_init_LIT_table`.

Integration role:
- This is the architecture plugin entrypoint consumed by generic simulator infrastructure and by GDB’s `target sim`.

Risks:
- `reg_size` returns bit counts (`32` or `64`), but `aarch64_reg_get/set` compare `length` against that value and pass it as a byte count to `put_le/get_le`. If `length` is in bytes, this is a unit mismatch and likely a bug.
- FP register debugger access uses `aarch64_get_FP_double` and `aarch64_set_FP_double((double) val)`, which appears to expose only a 64-bit floating interpretation, not raw SIMD/FP register bits.
- `remove_useless_symbols` calls `strstr(sym->name, ...)` before checking `sym->name == NULL`; that order is unsafe if null names are possible.
- `sim_open` hardcodes `current_alignment = NONSTRICT_ALIGNMENT`, explicitly weakening alignment enforcement relative to architectural options.

Study notes:
- Best file for understanding framework integration and externally visible register numbering.
- Compare the register bridge carefully with `aarch64_regno` and `cpustate.c`; the mismatches are the highest-signal review point here.
