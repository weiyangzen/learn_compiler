# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-e500l.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500l.xml`
Linux-flavored e500 XML; it includes `power-core.xml`, `power-spe.xml`, and `power-linux.xml` under architecture `powerpc:e500`. Purpose is to layer syscall-related pseudo-registers onto the SPE baseline. Study note: this is the simplest visible example where Linux composition causes a non-monotonic-looking generated register list.
