# Research: sources/binutils-gdb/sim/ppc/sim_callbacks.h

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/sim_callbacks.h`
Declares the callback-facing I/O, error, polling, and allocation surface used by psim when embedded in the GNU simulator framework. Important symbols are the `printf_filtered` remap, `error`, `sim_io_*` functions, global `simulator`, and `ZALLOC`; the singleton/global design is a clear limitation for reentrancy or multiple concurrent simulator instances.
