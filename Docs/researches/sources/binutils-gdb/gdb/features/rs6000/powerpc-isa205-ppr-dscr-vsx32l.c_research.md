# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx32l.c`
Generated 32-bit Linux ISA 2.05 + AltiVec + VSX + PPR + DSCR description; after the usual core/FPU/Linux/AltiVec blocks it adds `org.gnu.gdb.power.vsx` (`vs0h`-`vs31h`), `org.gnu.gdb.power.ppr` (`ppr`), and `org.gnu.gdb.power.dscr` (`dscr`). Important details are the stacked feature model and extra regnums 107-140. Integration role is a richer user-space register map for newer PPC CPUs; risk is cognitive, since many closely named vector/checkpointed registers appear in later files.
