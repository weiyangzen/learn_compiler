# Research: sources/binutils-gdb/sim/m32c/gdb-if.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/gdb-if.c`
GDB-facing adapter for the M32C minisim, wrapping the global-state simulator in a single fake `SIM_DESC`. `sim_open` initializes memory/registers, selects machine from BFD, and stores callbacks; `sim_load`, `sim_create_inferior`, `sim_read`, `sim_write`, `sim_fetch_register`, and `sim_store_register` bridge GDB operations to minisim globals and endian conversions via `get_le`/`put_le`. `sim_resume` loops `decode_opcode()` until step/stop/exit, with optional `TIMER_A` updates and Ctrl-C stop handling; command support is minimal (`sim trace`, `sim verbose`). Risks: only one live simulator instance is supported, many architectural registers are stubbed/unimplemented, and `m32c_sim_reg_intb` fetch appears to combine `r_intbl` twice rather than `r_intbh:r_intbl`.
