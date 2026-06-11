# Research: sources/binutils-gdb/sim/v850/interp.c

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/v850/interp.c`
Purpose: core V850 simulator front-end and interrupt/memory configuration logic. Important symbols are `do_interrupt` (reset/NMI/maskable interrupt delivery with PSW/ECR/PC bookkeeping and `sim_engine_restart`), `sim_open` (allocates state, installs interrupt hooks, defines memory regions, configures machine-specific PSW masks, and wires register/PC accessors), `sim_create_inferior`, and `v850_reg_fetch/store`; dependencies include `sim-main.h`, `sim-options.h`, `v850-sim.h`, generated `itable.h`, BFD, and newlib syscall mapping. Risks/study: interrupt type is inferred by pointer subtraction against `interrupt_names`, register fetch/store ignore `length`, global `State` reset in `sim_create_inferior` suggests single-state assumptions, and only CPU 0 is actively handled here.
