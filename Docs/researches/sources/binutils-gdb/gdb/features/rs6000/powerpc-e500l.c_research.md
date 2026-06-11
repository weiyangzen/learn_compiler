# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-e500l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500l.c`
Generated Linux e500 description; it sets `powerpc:e500`, emits core and SPE, then adds Linux `orig_r3`/`trap` into `tdesc_powerpc_e500l`. Important quirk: the code creates SPE `acc`/`spefscr` at 73/74 before creating Linux regs at 71/72, so feature creation order is not regnum order. Risk is assuming append order equals register number order when reading generated code.
