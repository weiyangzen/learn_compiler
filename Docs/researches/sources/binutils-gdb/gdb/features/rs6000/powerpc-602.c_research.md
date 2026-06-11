# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-602.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-602.c`
Generated PowerPC 602 description with standard core/FPU/OEA plus a `602` variant feature containing `hid*`, `iabr`, `tcr`, `ibr`, `esasrr`, `sebr`, `ser`, `sp`, `lt`. Integration is classic PowerPC baseline plus 602-specific supervisory/debug state. Risk is naming ambiguity around `sp`: here it is a processor-specific register, not the general stack pointer.
