# Research: sources/binutils-gdb/gdb/features/rs6000/power64-htm-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power64-htm-core.xml`
64-bit variant of checkpointed HTM core/control state. The `cr0`-`cr31` checkpoint regs are widened to 64 bits, while `ccr`/`cxer` remain 32-bit and `clr`/`cctr` are 64-bit. Risk is easy size confusion with the 32-bit HTM-core variant.
