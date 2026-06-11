# Research: sources/binutils-gdb/gprofng/src/gmon.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon.h`
Defines legacy gmon layout constants and profiling-related macros used by the gmon reader path. Key items are header sizes for BSD 4.4 and old BSD variants, `GMONVERSION`, histogram/call-graph sizing knobs (`HISTFRACTION`, `HASHFRACTION`, `ARCDENSITY`, `MINARCS`), `struct tostruct`, and `ROUNDUP`/`ROUNDDOWN`; the “raw” on-disk structs are documentation-only comments, which matters for ABI reasoning. Integration role is format description for gmon-compatible data; main risk is architecture/host-compiler sensitivity, especially the `__alpha__/__osf__` size special-case and reliance on implicit packing assumptions.
