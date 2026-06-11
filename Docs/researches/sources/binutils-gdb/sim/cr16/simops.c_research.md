# Research: sources/binutils-gdb/sim/cr16/simops.c

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cr16/simops.c`
Purpose: instruction semantic implementation file for CR16, plus trace formatting, condition evaluation, control-register writes, and trap/syscall emulation. Important symbols include `cond_stat`, `move_to_cr`, the `trace_input/trace_output_*` helpers, and a very large set of `OP_*` handlers implementing ALU ops, branches, loads/stores, bit ops, stack ops, and `excp`-based syscall/trap handling; semantics consume decoded operands from global `OP[]` and update `State`/PSR through macros from `cr16-sim.h`. Dependencies are simulator core halt/I/O APIs, BFD line lookup for tracing, host syscalls/newlib trap numbers, and generated `simops.h`; integration role is the execution backend reached from `interp.c` through function pointers in `Simops[]`. Risks are high: the code is macro-dense, globally stateful, partially generated-by-convention rather than by CGEN, and several visible handlers look suspicious on inspection (for example carry checks after truncation, duplicated operands like `OP_37_8`, address calculations such as `OP_185_14` using `OP[1]` twice, and broad host-syscall surface in `excp`).
