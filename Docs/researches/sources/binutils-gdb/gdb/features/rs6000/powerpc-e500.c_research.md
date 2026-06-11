# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-e500.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500.c`
Generated e500 description with SPE instead of classic FPU; it sets architecture `powerpc:e500`, emits normal core regs, then `org.gnu.gdb.power.spe` with `ev0h`-`ev31h`, `acc`, and `spefscr`, stored in `tdesc_powerpc_e500`. Important configuration is that SPE high halves occupy regnums 32-63 while `acc` and `spefscr` jump to 73-74, leaving gaps. Integration role is Freescale/NXP e500 debugging; risk is treating this like FPU-based PowerPC, since the feature model and numbering differ materially.
