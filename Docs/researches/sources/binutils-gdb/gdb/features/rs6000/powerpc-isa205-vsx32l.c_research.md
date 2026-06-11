# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-vsx32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-vsx32l.c`
Generated 32-bit Linux ISA 2.05 + AltiVec + VSX description; it is the same baseline as the PPR/DSCR variant but stops after `org.gnu.gdb.power.vsx`, exposing `vs0h`-`vs31h` without `ppr`/`dscr`. Important details are VSX regnums 107-138 and the reused `vec128` AltiVec type setup. Integration role is a mid-tier modern register layout; risk is confusion with the nearby file that adds only two more features but otherwise looks identical.
