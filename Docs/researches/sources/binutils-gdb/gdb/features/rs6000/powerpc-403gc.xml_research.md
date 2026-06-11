# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-403gc.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-403gc.xml`
XML target for 403GC, composing core/FPU/OEA plus a `403GC` implementation-specific feature. It adds a few MMU/cache/timebase-related registers beyond the 403 base. Study note: because the additional regs are appended, the file documents a strict superset relationship relative to `powerpc-403.xml`.
