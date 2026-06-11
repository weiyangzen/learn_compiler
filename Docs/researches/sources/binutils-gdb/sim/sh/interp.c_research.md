# Research: sources/binutils-gdb/sim/sh/interp.c

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/sh/interp.c`
Purpose: main SH simulator runtime: memory model, trap/syscall emulation, generated instruction execution, profiling, GDB register access, and simulator lifecycle hooks.

Important symbols/configuration:
- Global architectural/runtime state: `saved_state`.
- Generated decode artifacts: `sh_jump_table`, `sh_dsp_table`, `ppi_table`, plus included `ppi.c` and `code.c`.
- Register/status macros for SH core, banked registers, DSP/FP state, and memory access.
- Memory and exception helpers: fast read/write paths, special-address handling, bus-error logic.
- Runtime engine: `sim_resume`.
- GDB integration: `sh_reg_store`, `sh_reg_fetch`, `sim_stop_reason`, `sh_pc_get/set`.
- Simulator lifecycle/config: `sim_open`, `sim_create_inferior`, `sim_do_command`, `sim_read`, `sim_write`, `sim_info`.
- DSP/loop helpers: `init_dsp`, `get_loop_bounds`, `get_loop_bounds_ext`, `do_long_move_insn`, `do_blog_insn`.

Dependencies:
- GNU sim framework headers (`sim/callback.h`, `sim/sim.h`, `sim-base.h`, `sim-options.h`, etc.).
- BFD for machine selection/start address.
- Generated `code.c`/`ppi.c`/tables from `gencode.c`.
- `sh-sim.h` for `saved_state_type`.

Integration role:
- This is the SH simulator proper: it owns execution, memory, host interfacing, profiling, and debugger-facing register transport.
- Uses generated code as an embedded interpreter backend while keeping platform/runtime concerns in handwritten C.

Risks:
- Very macro-heavy and stateful; control flow uses `goto top`, delay-slot state, and included generated code.
- Global singleton `saved_state` means non-reentrant design.
- Several “special address” and endian conversions are subtle; mistakes can corrupt IO/DSP behavior.
- Trap/syscall emulation mixes host calls, byte swapping, and target ABI assumptions.

Study notes:
- Read in layers: `saved_state`/macros, memory helpers, `trap`, DSP helpers, then `sim_resume`.
- `sim_resume` is the execution loop, but much opcode logic lives in generated `code.c`.
- `init_dsp` dynamically swaps opcode tables depending on `bfd_mach`, so architecture selection affects decode tables at runtime.
