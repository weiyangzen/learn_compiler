# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx32l.c`
Large generated 32-bit Linux ISA 2.07 description with VSX, PPR, DSCR, TAR, EBB, PMU, and HTM checkpoint state. Important symbols are the extra feature groups `power.tar`, `power.ebb`, `power.linux.pmu`, `power.htm.spr`, `power.htm.core`, `power.htm.fpu`, `power.htm.altivec`, `power.htm.vsx`, `power.htm.ppr`, `power.htm.dscr`, and `power.htm.tar`; notable study point is that `cr0`-`cr31` in `org.gnu.gdb.power.htm.core` are 32-bit checkpointed registers, easy to misread as condition-register fields by name alone. Integration role is full transactional-memory-aware Linux debugging; risks are extreme regmap complexity and the use of the flag argument `0` on many auxiliary regs, which signals they are treated differently from ordinary always-present core regs.
